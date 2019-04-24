# SolidProxy
A solid proxy can be configured in a similar way as the ASP.Net Core middleware.

![solidproxy.png](solidproxy.png)

A simple logging middleware can be built like this:

    public class MethodConsoleLogger<TObject, TMethodType, TPipeline> 
       : ISolidProxyInvocationStep<TObject, TMethodType, TPipeline>
    {
        public async Task<TPipeline> Handle(
            Func<Task<TPipeline>> next, 
            ISolidProxyInvocation<TObject, TMethodType, TPipeline> invocation)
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
The proxy uses the type converter to box all the return values as Tasks&lt;TPipeline&gt;. This means that regardless of whether you have a method that returns an int or Task&lt;int&gt; the pipline will operate on the Task&lt;int&gt;. When the pipeline has finished exectuting the return type is converted back the method type.

At any stage in the pipeline the execution can be aborted by returning a result or throwing an exception.

## Overhead
Of course there is going to be overhead in this type of solution. If you are looking for a pure AOP functionality this proxy is not meant for you. You will get much better performance from a framework such as [Postsharp](https://www.postsharp.net/).

Comparing invocations performed directly on the resolved object and invocations through the proxy we can see an overhead of approximately 3-4 times when using async tasks. If a million invocations such as

    for(int i = 0; i < 1000*1000; i++) {
      await serviceProvider.GetRequiredService<ITestInterface>().GetIntAsync(i);
    }

Takes 1.4 seconds without the proxy it will take about 5.5 seconds when the implementation is wrapped using the solid proxy. There is a test case called "InvocationOverheadTest" that emits the actual numbers. Since we are converting all the types into Task&lt;T&gt; objects in the pipeline we get an enormous overhead when comparing with primitive structures such as int.

    1000000 plain-ResolveAndGetInt invocations took 00:00:00.0764462
    1000000 plain-ResolveOnceAndGetInt invocations took 00:00:00.0077742
    1000000 plain-ResolveOnceAndGetIntAsync invocations took 00:00:01.3882895

    1000000 wrapped-ResolveAndGetInt invocations took 00:00:05.8141656
    1000000 wrapped-ResolveOnceAndGetInt invocations took 00:00:02.1714159
    1000000 wrapped-ResolveOnceAndGetIntAsync invocations took 00:00:05.4872995

## Usage
This project is used in the [SolidRpc](https://github.com/aarrgard/solidrpc/wiki) project to implement the rpc bindings.