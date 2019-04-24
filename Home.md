# SolidProxy
A solid proxy can be configured in a similar way as the ASP.Net Core middleware.

![solidproxy.png](solidproxy.png)

A simple logging middleware can be build like this:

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
 
