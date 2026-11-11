[WebMarkupMin.AspNetCore3](https://www.nuget.org/packages/WebMarkupMin.AspNetCore3) package is suitable for use in web applications written in ASP.NET Core 3.1 and 5.

This package contains one ASP.NET Core Middleware - <code title="WebMarkupMin.AspNetCore3.WebMarkupMinMiddleware">WebMarkupMinMiddleware</code>.

## Specificity of configuration

In ASP.NET Core 3.1+ applications configuring of WebMarkupMin maked in `Startup.cs`:

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

using WebMarkupMin.AspNetCore3;
…

namespace WebMarkupMin.Sample.AspNetCore31.Mvc31
{
    public class Startup
    {
        …
        // This method gets called by the runtime.
        // Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            …
            // Add WebMarkupMin services.
            services.AddWebMarkupMin()
                .AddHtmlMinification()
                .AddXmlMinification()
                .AddHttpCompression()
                ;

            // Add framework services.
            services.AddControllersWithViews();
            …
        }

        // This method gets called by the runtime.
        // Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            …
            app.UseWebMarkupMin();

            app.UseEndpoints(endpoints =>
            {
                …
            });
        }
    }
}
```

In the `ConfigureServices` method of `Startup` class is performed setup of the dependency injection.
Using the <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServiceCollectionExtensions.AddWebMarkupMin">AddWebMarkupMin</code> extension method and its child methods (<code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddHtmlMinification">AddHtmlMinification</code>, <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddXmlMinification">AddXmlMinification</code> and <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddHttpCompression">AddHttpCompression</code>) we add WebMarkupMin services to the services container:

 1. <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServiceCollectionExtensions.AddWebMarkupMin">AddWebMarkupMin</code> method adds a following services in the form of singletons: <code title="WebMarkupMin.Core.Loggers.NullLogger">NullLogger</code> (implementation of <code title="WebMarkupMin.Core.Loggers.ILogger">ILogger</code> interface), <code title="WebMarkupMin.Core.KristensenCssMinifierFactory">KristensenCssMinifierFactory</code> (implementation of <code title="WebMarkupMin.Core.ICssMinifierFactory">ICssMinifierFactory</code> interface) and <code title="WebMarkupMin.Core.CrockfordJsMinifierFactory">CrockfordJsMinifierFactory</code> (implementation of <code title="WebMarkupMin.Core.IJsMinifierFactory">IJsMinifierFactory</code> interface).
 2. <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddHtmlMinification">AddHtmlMinification</code> method adds a <code title="WebMarkupMin.AspNetCore3.HtmlMinificationManager">HtmlMinificationManager</code> (implementation of <code title="WebMarkupMin.AspNet.Common.IHtmlMinificationManager">IHtmlMinificationManager</code> interface) service in the form of singleton. Also there is a similar method – <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddXhtmlMinification">AddXhtmlMinification</code>, which registers <code title="WebMarkupMin.AspNetCore3.XhtmlMinificationManager">XhtmlMinificationManager</code> class as an implementation of <code title="WebMarkupMin.AspNet.Common.IXhtmlMinificationManager">IXhtmlMinificationManager</code> interface.
 3. <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddXmlMinification">AddXmlMinification</code> method adds a <code title="WebMarkupMin.AspNetCore3.XmlMinificationManager">XmlMinificationManager</code> (implementation of <code title="WebMarkupMin.AspNet.Common.IXmlMinificationManager">IXmlMinificationManager</code> interface) service in the form of singleton.
 4. <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddHttpCompression">AddHttpCompression</code> method adds a <code title="WebMarkupMin.AspNetCore3.HttpCompressionManager">HttpCompressionManager</code> (implementation of <code title="WebMarkupMin.AspNet.Common.IHttpCompressionManager">IHttpCompressionManager</code> interface) service in the form of singleton.

In fact, child methods are responsible for plugging of individual WebMarkupMin features (for example, if you do not call <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddHtmlMinification">AddHtmlMinification</code> method, then HTML minification will not be available).


In the `Configure` method of `Startup` class is performed registration of middlewares.
Using the <code title="WebMarkupMin.AspNetCore3.BuilderExtensions.UseWebMarkupMin">UseWebMarkupMin</code> method we add an instance of <code title="WebMarkupMin.AspNetCore3.WebMarkupMinMiddleware">WebMarkupMinMiddleware</code> class to the ASP.NET request pipeline.
Calling of this method must be done directly before calling of `UseEndpoints` method or another method responsible for registering routes, because <code title="Microsoft.AspNetCore.Builder.RouterMiddleware">RouterMiddleware</code> completes call chain of middlewares.

Consider a example of advanced configuring of the WebMarkupMin services:

```csharp
using System.Collections.Generic;
using System.IO.Compression;

using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

using WebMarkupMin.AspNet.Common.Compressors;
using WebMarkupMin.AspNet.Common.UrlMatchers;
using WebMarkupMin.AspNet.Zstd;
using WebMarkupMin.AspNetCore3;
using WebMarkupMin.Core;
using WebMarkupMin.NUglify;
…

namespace WebMarkupMin.Sample.AspNetCore31.Mvc31
{
    public class Startup
    {
        …
        // This method gets called by the runtime.
        // Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            …
            // Add WebMarkupMin services.
            services.AddWebMarkupMin(options =>
            {
                options.AllowMinificationInDevelopmentEnvironment = true;
                options.AllowCompressionInDevelopmentEnvironment = true;
            })
                .AddHtmlMinification(options =>
                {
                    options.ExcludedPages = new List<IUrlMatcher>
                    {
                        new WildcardUrlMatcher("/minifiers/x*ml-minifier"),
                        new ExactUrlMatcher("/contact")
                    };

                    HtmlMinificationSettings settings = options.MinificationSettings;
                    settings.RemoveRedundantAttributes = true;
                    settings.RemoveHttpProtocolFromAttributes = true;
                    settings.RemoveHttpsProtocolFromAttributes = true;

                    options.CssMinifierFactory = new NUglifyCssMinifierFactory();
                    options.JsMinifierFactory = new NUglifyJsMinifierFactory();
                })
                .AddXhtmlMinification(options =>
                {
                    options.IncludedPages = new List<IUrlMatcher>
                    {
                        new WildcardUrlMatcher("/minifiers/x*ml-minifier"),
                        new ExactUrlMatcher("/contact")
                    };

                    XhtmlMinificationSettings settings = options.MinificationSettings;
                    settings.RemoveRedundantAttributes = true;
                    settings.RemoveHttpProtocolFromAttributes = true;
                    settings.RemoveHttpsProtocolFromAttributes = true;

                    options.CssMinifierFactory = new KristensenCssMinifierFactory();
                    options.JsMinifierFactory = new CrockfordJsMinifierFactory();
                })
                .AddXmlMinification(options =>
                {
                    XmlMinificationSettings settings = options.MinificationSettings;
                    settings.CollapseTagsWithoutContent = true;
                })
                .AddHttpCompression(options =>
                {
                    options.CompressorFactories = new List<ICompressorFactory>
                    {
                        new LegacyZstdCompressorFactory(new LegacyZstdCompressionSettings
                        {
                            Level = CompressionLevel.Fastest
                        }),
                        new BrotliCompressorFactory(new BrotliCompressionSettings
                        {
                            Level = CompressionLevel.Fastest
                        }),
                        new DeflateCompressorFactory(new DeflateCompressionSettings
                        {
                            Level = CompressionLevel.Fastest
                        }),
                        new GZipCompressorFactory(new GZipCompressionSettings
                        {
                            Level = CompressionLevel.Fastest
                        })
                    };
                })
                ;
            …
        }
        …
    }
}
```

From the above code it is seen, that the WebMarkupMin methods (<code title="WebMarkupMin.AspNetCore3.WebMarkupMinServiceCollectionExtensions.AddWebMarkupMin">AddWebMarkupMin</code>, <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddHtmlMinification">AddHtmlMinification</code>, <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddXhtmlMinification">AddXhtmlMinification</code>, <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddXmlMinification">AddXmlMinification</code> and <code title="WebMarkupMin.AspNetCore3.WebMarkupMinServicesBuilder.AddHttpCompression">AddHttpCompression</code>) now take delegates as parameters, through which you can specify the markup minification options (<code title="WebMarkupMin.AspNetCore3.WebMarkupMinOptions">WebMarkupMinOptions</code>, <code title="WebMarkupMin.AspNetCore3.HtmlMinificationOptions">HtmlMinificationOptions</code>, <code title="WebMarkupMin.AspNetCore3.XhtmlMinificationOptions">XhtmlMinificationOptions</code>, <code title="WebMarkupMin.AspNetCore3.XmlMinificationOptions">XmlMinificationOptions</code> and <code title="WebMarkupMin.AspNetCore3.HttpCompressionOptions">HttpCompressionOptions</code>).

If the values of the `CssMinifierFactory` and `JsMinifierFactory` properties are not explicitly specified in the HTML/XHTML minification options, then they will be obtained from the services container.
To override their default values, you need to register new implementations of the <code title="WebMarkupMin.Core.ICssMinifierFactory">ICssMinifierFactory</code> and <code title="WebMarkupMin.Core.IJsMinifierFactory">IJsMinifierFactory</code> interfaces as services:


```csharp
…
using Microsoft.Extensions.DependencyInjection;
…

…
using WebMarkupMin.AspNetCore3;
using WebMarkupMin.Core;
using WebMarkupMin.NUglify;
…

        public void ConfigureServices(IServiceCollection services)
        {
            …
            // Override the default CSS and JS minifier factories for WebMarkupMin.
            services.AddSingleton<ICssMinifierFactory, NUglifyCssMinifierFactory>();
            services.AddSingleton<IJsMinifierFactory, NUglifyJsMinifierFactory>();
            …

            // Add WebMarkupMin services to the services container.
            services.AddWebMarkupMin(…)
            …
        }
…
```

Similarly, you can change the logger, that is used by default:

```csharp
…
using Microsoft.Extensions.DependencyInjection;
…

…
using WebMarkupMin.AspNetCore3;
using WebMarkupMin.Core;
…

using IWmmLogger = WebMarkupMin.Core.Loggers.ILogger;
using WmmAspNetCoreLogger = WebMarkupMin.AspNetCore3.AspNetCoreLogger;
…

        public void ConfigureServices(IServiceCollection services)
        {
            …
            // Override the default logger for WebMarkupMin.
            services.AddSingleton<IWmmLogger, WmmAspNetCoreLogger>();
            …

            // Add WebMarkupMin services to the services container.
            services.AddWebMarkupMin(…)
            …
        }
…
```