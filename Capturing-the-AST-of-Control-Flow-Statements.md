# Problem statement

Take this code
```cpp
int collatz(uint32_t num)
{
    while (true)
    {
        if (num&0x1u)
            num = num*3+1;
        else
            num /= 2;

        if (num==1)
        {
            return 0;
            assert(false,"SHOULD NEVER HAPPEN");
        }
    }
    return -1;
}
```

Naturally it should be evident that without the ability to "compile time reflect compound statements" there's no amount of operator overloading (even with globals) that will let us capture the AST of this function verbatim

# From within C++ and without modifying Clang

## Breaking out of control flow

In order to be able to capture the AST, we would need the ability to "overload control flow keywords".

Sadly no such capability exists and we need to resolve to using macros to define our own alternatives. Also due to their limitations, macros "force" a certain syntax on us.
```cpp
template<ExecutionMode executionMode>
int collatz(executionMode::uint32_t num)
{
    NBL_WHILE(true)
        NBL_IF (num&0x1u)
            num = num*3+1;
        NBL_ELSE
            num /= 2;

        NBL_IF (num==1)
        {
            NBL_TYPED_RETURN_FCF(0);
            assert(false,"SHOULD NEVER HAPPEN");
        }
    NBL_TYPED_CF_END
    return -1;
}
```

The way that these macros need to work when capturing the AST, would be by encapsulating their compound statements, with strictly no control flow keywords, into temporary anonymous lambdas.

However, our macro definition would not be able to change because we compile both host and device code at the same time, i.e. we wouldn't be able to do
```cpp
#ifdef NBL_SHADERS_COMPILE_HOST
  #define NBL_WHILE while
  #define NBL_TYPED_CF_END }
#else
  // something else
#endif
```

Therefore we'd need a common macro and a little bit of template magic on the `while_` (to be explained in the following section) to specialize
```cpp
namespace impl
{

template
struct flow_return_base_t
{
    enum class state_t : uint8_t
    {
        CONTINUE=0,
        BREAK=1,
        RETURN=2
    };
    state_t state = state_t::CONTINUE;

    inline operator bool() const {return state==state_t::RETURN;}
};

using namespace std::experimental::reflect;
template<ScopeMember scope_member_r>
struct return_type_helper
{
    using type = get_reflected_type_t<get_type_t<get_scope_t<scope_member_r>>>;
};
template<ScopeMember scope_member_r>
using return_type_helper_v = typename return_type_helper<scope_member_r>::type;

}


#define NBL_CONTINUE return impl::flow_return_base_t::state_t::CONTINUE
#define NBL_BREAK_FCF return impl::flow_return_base_t::state_t::BREAK
#define NBL_VOID_RETURN_FCF return impl::flow_return_base_t::state_t::RETURN
#define NBL_TYPED_RETURN_FCF(...) NBL_RETVAL.value=(__VA_ARGS__); NBL_VOID_RETURN_FCF


template<ExecutionMode executionMode, class ExpressionLambda, class LoopLambda>
struct while_;

#define NBL_WHILE_COND {auto NBL_WHILE_LOOP=impl::while_<executionMode>([&]() -> executionMode::bool_t {return 
#define NBL_WHILE_ENDCOND ;}, \
    [&](auto& NBL_RETVAL) -> impl::flow_return_base_t::state_t \
    {
#define NBL_IMPL_ENDWHILE NBL_CONTINUE; \
    });
#define NBL_VOID_CF_END NBL_IMPL_ENDWHILE \
        if (NBL_WHILE_LOOP.template operator()<void>()) \
            return; \
    }
#define NBL_TYPED_CF_END NBL_IMPL_ENDWHILE \
        if (auto NBL_RESULT = NBL_WHILE_LOOP.template operator()<impl::return_type_helper_v<reflexpr(NBL_WHILE_LOOP)>>(); NBL_RESULT) \
            return std::move(NBL_RESULT); \
    }
```

As you can see we need a tiny dash of Reflection TS to figure out the "return type" of the loop statement lambda that could have been incurred by a `return` from the control flow.

### Evaluating Specialization

In order to restore the control flow we need to do some gymnastics
```cpp
namespace impl
{


template<typename T=void>
struct flow_return_t;

template<ExecutionMode executionMode>
struct flow_return_t<void> : flow_return_base_t
{
};

template<typename T>
struct flow_return_t<T> final : flow_return_base_t
{
    inline operator T&&() {return std::move(value);}

    T value;
};

template<class ExpressionLambda, class LoopLambda>
struct while_<ExecutionMode::Evaluation,ExpressionLambda,LoopLambda> final
{
    inline while_(ExpressionLambda&& expressionLambda, LoopLambda&& loopLambda)
        : m_expressionLambda(std::move(expressionLambda)), m_loopLambda(std::move(loopLambda)) {}

    template<typename return_type>
    inline flow_return_t<ExecutionMode::Evaluation,return_type> operator()() 
    {
        flow_return_t<ExecutionMode::Evaluation,return_type> retval;
        while (retval.state==flow_return_t<ExecutionMode::Evaluation>::state_t::CONTINUE && m_expressionLambda())
            retval.state = m_loopLambda(retval);
        return retval;
    }

private:
    ExpressionLambda m_expressionLambda;
    LoopLambda m_loopLambda;
};


}
```

### AST Recording Specialization


In order to restore the control flow we need to do some gymnastics
```cpp
namespace impl
{

template<class ExpressionLambda, class LoopLambda>
struct while_<ExecutionMode::RecordAST,ExpressionLambda,LoopLambda> final
{
    inline while_(ExpressionLambda&& expressionLambda, LoopLambda&& loopLambda)
        : m_expressionLambda(std::move(expressionLambda)), m_loopLambda(std::move(loopLambda)) {}

    template<typename return_type>
    inline AST::NodePtr operator()() 
    {
        // backup the ast as it was and begin a new one
        auto backup = tlAST;

        // get our AST branches for the parts of the loop
        tlAST = std::make_shared<AST::BooleanStatement>();
        auto conditionNode = m_expressionLambda();
        tlAST = std::make_shared<AST::LoopCompoundStatement>();
        flow_return_t<return_type> dummy_retval;
        auto whileNode = std::make_shared<AST::WhileNode>(conditionNode,m_loopLambda(retval));

        tlAST = std::make_shared<AST::Statement>(backup,whileNode);
        return whileNode;
    }

private:
    ExpressionLambda m_expressionLambda;
    LoopLambda m_loopLambda;
};


}
```

# Using a Clang Plugin

Everything stays as is, no templating on function return type and types used within necessary.