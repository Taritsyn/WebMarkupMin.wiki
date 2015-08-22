In ASP.NET 5 applications registration of extensions and their configuring is made in the same file - `Startup.cs`.

## Registration of extensions

Consider the example of extensions registration:

```csharp
using Microsoft.AspNet.Builder;
using Microsoft.AspNet.Hosting;
using Microsoft.Framework.Configuration;
using Microsoft.Framework.DependencyInjection;
using Microsoft.Framework.Logging;
using Microsoft.Framework.Runtime;

using WebMarkupMin.AspNet5;
using WebMarkupMin.Sample.Logic.Services;

namespace WebMarkupMin.Sample.AspNet5Core.Mvc6
{
	public class Startup
	{
		…

		// This method gets called by the runtime.
		public void ConfigureServices(IServiceCollection services)
		{
			…

			// Add WebMarkupMin services to the services container.
			services.AddWebMarkupMin()
				.AddHtmlMinification()
				.AddXmlMinification()
				.AddHttpCompression()
				;

			// Add MVC services to the services container.
			services.AddMvc();
			…
		}

		// Configure is called after ConfigureServices is called.
		public void Configure(IApplicationBuilder app, IHostingEnvironment env,
			ILoggerFactory loggerFactory)
		{
			…
			app.UseWebMarkupMin();

			// Add MVC to the request pipeline.
			app.UseMvc(routes =>
			{
				…
			});
		}
	}
}
```

<code title="WebMarkupMin.AspNet5.WebMarkupMinServiceCollectionExtensions.AddWebMarkupMin">AddWebMarkupMin</code> extension method and its child methods (<code title="WebMarkupMin.AspNet5.WebMarkupMinServicesBuilder.AddHtmlMinification">AddHtmlMinification</code>, <code title="WebMarkupMin.AspNet5.WebMarkupMinServicesBuilder.AddXmlMinification">AddXmlMinification</code> and <code title="WebMarkupMin.AspNet5.WebMarkupMinServicesBuilder.AddHttpCompression">AddHttpCompression</code>) add WebMarkupMin services to the services container:

 1. <code title="WebMarkupMin.AspNet5.WebMarkupMinServiceCollectionExtensions.AddWebMarkupMin">AddWebMarkupMin</code> method adds a following services in the form of singletons: <code title="WebMarkupMin.Core.Loggers.ThrowExceptionLogger">ThrowExceptionLogger</code> (implementation of <code title="WebMarkupMin.Core.Loggers.ILogger">ILogger</code> interface), <code title="WebMarkupMin.Core.KristensenCssMinifierFactory">KristensenCssMinifierFactory</code> (implementation of <code title="WebMarkupMin.Core.ICssMinifierFactory">ICssMinifierFactory</code> interface) and <code title="WebMarkupMin.Core.CrockfordJsMinifierFactory">CrockfordJsMinifierFactory</code> (implementation of <code title="WebMarkupMin.Core.IJsMinifierFactory">IJsMinifierFactory</code> interface).
 2. <code title="WebMarkupMin.AspNet5.WebMarkupMinServicesBuilder.AddHtmlMinification">AddHtmlMinification</code> method adds a <code title="WebMarkupMin.AspNet5.HtmlMinificationManager">HtmlMinificationManager</code> (implementation of <code title="WebMarkupMin.AspNet.Common.IHtmlMinificationManager">IHtmlMinificationManager</code> interface) service in the form of singleton. Also there is a similar method – <code title="WebMarkupMin.AspNet5.WebMarkupMinServicesBuilder.AddXhtmlMinification">AddXhtmlMinification</code>, which registers <code title="WebMarkupMin.AspNet5.XhtmlMinificationManager">XhtmlMinificationManager</code> class as an implementation of <code title="WebMarkupMin.AspNet.Common.IXhtmlMinificationManager">IXhtmlMinificationManager</code> interface.
 3. <code title="WebMarkupMin.AspNet5.WebMarkupMinServicesBuilder.AddXmlMinification">AddXmlMinification</code> method adds a <code title="WebMarkupMin.AspNet5.XmlMinificationManager">XmlMinificationManager</code> (implementation of <code title="WebMarkupMin.AspNet.Common.IXmlMinificationManager">IXmlMinificationManager</code> interface) service in the form of singleton.
 4. <code title="WebMarkupMin.AspNet5.WebMarkupMinServicesBuilder.AddHttpCompression">AddHttpCompression</code> method adds a <code title="WebMarkupMin.AspNet5.HttpCompressionManager">HttpCompressionManager</code> (implementation of <code title="WebMarkupMin.AspNet.Common.IHttpCompressionManager">IHttpCompressionManager</code> interface) service in the form of singleton.

In fact, child methods are responsible for plugging of individual WebMarkupMin features. Their usage is a bit like registration of HTTP modules from the WebMarkupMin.AspNet4.HttpModules package in `Web.config` file.