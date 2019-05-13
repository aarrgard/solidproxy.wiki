# SolidProxy
A solid proxy can be configured in a similar way as the ASP.Net Core middleware.

![solidproxy.png](solidproxy.png)

A simple logging middleware can be built like this:

    public class MethodConsoleLogger<TObject, TMethod, TAdvice> 
       : ISolidProxyInvocationAdvice<TObject, TMethod, TAdvice>
    {
        public async Task<TMethod> Handle(
            Func<Task<TAdvice>> next, 
            ISolidProxyInvocation<TObject, TMethodType, TAdvice> invocation)
        {
            try {
                Console.WriteLine($"Entering {invocation.Configuration.MethodInfo.Name}");
                return await next();
            } finally {
                Console.WriteLine($"Exited {invocation.Configuration.MethodInfo.Name}");            
            }
        }
    }

## So whats going on here
The proxy uses the type converter to box all the return values as Task&lt;TAdvice&gt;. This means that regardless of whether you have a method that returns an int or Task&lt;int&gt; the pipline will operate on the Task&lt;int&gt;. When the pipeline has finished exectuting the return type is converted back the method type.

At any stage in the pipeline the execution can be aborted by returning a result or throwing an exception.

## Setup
The proxies and advices are configured after the IoC container has been populated with your interfaces and classes. Have a look at the [setup](Setup) page to get some examples.

You can also have a look at the [InvocationAdvice](InvocationAdvice) page to get a better idea of how the aop advices(middleware) can be implemented or [configured](ConfigurationScopes).

## Overhead
Of course there is going to be an overhead in this type of solution. If you are looking for a pure AOP functionality this proxy is not meant for you. You will get much better performance from a framework such as [Postsharp](https://www.postsharp.net/).

Comparing invocations performed directly on the resolved object and invocations through the proxy we can see an overhead of approximately 3-4 times when using async tasks. If a million invocations such as

    for(int i = 0; i < 1000*1000; i++) {
      await serviceProvider.GetRequiredService<ITestInterface>().GetIntAsync(i);
    }

Takes 1.4 seconds without the proxy it will take about 5.5 seconds when the implementation is wrapped using the solid proxy. There is a test case called "InvocationOverheadTest" that emits the actual numbers. Since we are converting all the types into Task&lt;T&gt; objects in the pipeline we get an enormous overhead when comparing with primitive structures such as int that does not use the state machine.

    1000000 plain-ResolveAndGetInt invocations took 00:00:00.0764462
    1000000 plain-ResolveOnceAndGetInt invocations took 00:00:00.0077742
    1000000 plain-ResolveOnceAndGetIntAsync invocations took 00:00:01.3882895

    1000000 wrapped-ResolveAndGetInt invocations took 00:00:05.8141656
    1000000 wrapped-ResolveOnceAndGetInt invocations took 00:00:02.1714159
    1000000 wrapped-ResolveOnceAndGetIntAsync invocations took 00:00:05.4872995

### Analyzing the numbers
 * As you can see there is as 1000%(.007=>.076) overhead when resolving the actual implementation compared to just invoking the reference store in a variable. These numbers does not have anything to do with the SolidProxy since it has not been configured.

 * The wrapped version shows a similar overhead of 250%(2.171=>5.814) when resolving the interface compared to not doing it.
 * Wrapping an interface that returns a primitive the overhead becomes rediculous(0.076=>5.814). Almost x100 times slower.
 * The async return values that uses the state machine shows a reasonable overhead of 350%(1.388=>5.487).

Since the proxy is intended to be used at the peer of an application, perhaps replacing an existing ASP.Net Core middleware or implemeting retry policies, the overhead is probably acceptable. 

## Usage
This project is used in the [SolidRpc](https://github.com/aarrgard/solidrpc/wiki) project to implement the rpc bindings.