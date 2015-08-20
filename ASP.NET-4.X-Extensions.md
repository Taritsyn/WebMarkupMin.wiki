Configuration of ASP.NET 4.X extensions are made through special classes: <code title="WebMarkupMin.AspNet4.Common.WebMarkupMinConfiguration">WebMarkupMinConfiguration</code>, <code title="WebMarkupMin.AspNet4.Common.HtmlMinificationManager">HtmlMinificationManager</code>, <code title="WebMarkupMin.AspNet4.Common.XhtmlMinificationManager">XhtmlMinificationManager</code> and <code title="WebMarkupMin.AspNet4.Common.XmlMinificationManager">XmlMinificationManager</code>. Configuring of WebMarkupMin in many ways resembles configuration of the [Microsoft ASP.NET Web Optimization Framework](http://aspnetoptimization.codeplex.com/).

In ASP.NET MVC and Web Forms applications configuring of WebMarkupMin maked in `App_Start/WebMarkupMinConfig.cs` file:

```csharp
using System.Collections.Generic;

using WebMarkupMin.AspNet.Common;
using WebMarkupMin.AspNet.Common.UrlMatchers;
using WebMarkupMin.AspNet4.Common;
using WebMarkupMin.Core;
using WebMarkupMin.MsAjax;
using WebMarkupMin.Yui;

namespace WebMarkupMin.Sample.AspNet4.Mvc4
{
	public class WebMarkupMinConfig
	{
		public static void Configure(WebMarkupMinConfiguration configuration)
		{
			configuration.AllowMinificationInDebugMode = true;
			configuration.AllowCompressionInDebugMode = true;

			IHtmlMinificationManager htmlMinificationManager = HtmlMinificationManager.Current;
			htmlMinificationManager.ExcludedPages = new List<IUrlMatcher>
			{
				new WildcardUrlMatcher("/minifiers/x*ml-minifier"),
				new ExactUrlMatcher("/contact")
			};
			HtmlMinificationSettings htmlMinificationSettings = htmlMinificationManager.MinificationSettings;
			htmlMinificationSettings.RemoveRedundantAttributes = true;
			htmlMinificationSettings.RemoveHttpProtocolFromAttributes = true;
			htmlMinificationSettings.RemoveHttpsProtocolFromAttributes = true;
			htmlMinificationManager.CssMinifierFactory = new MsAjaxCssMinifierFactory();
			htmlMinificationManager.JsMinifierFactory = new MsAjaxJsMinifierFactory();

			IXhtmlMinificationManager xhtmlMinificationManager = XhtmlMinificationManager.Current;
			xhtmlMinificationManager.IncludedPages = new List<IUrlMatcher>
			{
				new WildcardUrlMatcher("/minifiers/x*ml-minifier"),
				new ExactUrlMatcher("/contact")
			};
			XhtmlMinificationSettings xhtmlMinificationSettings = xhtmlMinificationManager.MinificationSettings;
			xhtmlMinificationSettings.RemoveRedundantAttributes = true;
			xhtmlMinificationSettings.RemoveHttpProtocolFromAttributes = true;
			xhtmlMinificationSettings.RemoveHttpsProtocolFromAttributes = true;
			xhtmlMinificationManager.CssMinifierFactory = new YuiCssMinifierFactory();
			xhtmlMinificationManager.JsMinifierFactory = new YuiJsMinifierFactory();

			IXmlMinificationManager xmlMinificationManager = XmlMinificationManager.Current;
			XmlMinificationSettings xmlMinificationSettings = xmlMinificationManager.MinificationSettings;
			xmlMinificationSettings.CollapseTagsWithoutContent = true;
		}
	}
}
```

In order for these configuration settings to take effect, you must also add the `WebMarkupMinConfig.Configure` method call in the `Global.asax` file:

```csharp
using System.Web;
...
using System.Web.Routing;

using WebMarkupMin.AspNet4.Common;

namespace WebMarkupMin.Sample.AspNet4.Mvc4
{
	public class MvcApplication : HttpApplication
	{
		protected void Application_Start()
		{
			...
			RouteConfig.RegisterRoutes(RouteTable.Routes);
			WebMarkupMinConfig.Configure(WebMarkupMinConfiguration.Instance);
			...
		}
	}
}
```

In ASP.NET Web Pages sites instead of the `App_Start/WebMarkupMinConfig.cs` and `Global.asax` files is used only one file - `_AppStart.cshtml`:

```csharp
...
@using WebMarkupMin.AspNet.Common;
@using WebMarkupMin.AspNet.Common.UrlMatchers;
@using WebMarkupMin.AspNet4.Common;
@using WebMarkupMin.Core;
@using WebMarkupMin.MsAjax;
@using WebMarkupMin.Yui;

@{
	...
	WebMarkupMinConfiguration configuration = WebMarkupMinConfiguration.Instance;
	configuration.AllowMinificationInDebugMode = true;
	configuration.AllowCompressionInDebugMode = true;

	IHtmlMinificationManager htmlMinificationManager = HtmlMinificationManager.Current;
	htmlMinificationManager.ExcludedPages = new List<IUrlMatcher>
	{
		new ExactUrlMatcher("/Contact")
	};
	HtmlMinificationSettings htmlMinificationSettings = htmlMinificationManager.MinificationSettings;
	htmlMinificationSettings.RemoveRedundantAttributes = true;
	htmlMinificationSettings.RemoveHttpProtocolFromAttributes = true;
	htmlMinificationSettings.RemoveHttpsProtocolFromAttributes = true;
	htmlMinificationManager.CssMinifierFactory = new MsAjaxCssMinifierFactory();
	htmlMinificationManager.JsMinifierFactory = new MsAjaxJsMinifierFactory();

	IXhtmlMinificationManager xhtmlMinificationManager = XhtmlMinificationManager.Current;
	xhtmlMinificationManager.IncludedPages = new List<IUrlMatcher>
	{
		new ExactUrlMatcher("/Contact")
	};
	XhtmlMinificationSettings xhtmlMinificationSettings = xhtmlMinificationManager.MinificationSettings;
	xhtmlMinificationSettings.RemoveRedundantAttributes = true;
	xhtmlMinificationSettings.RemoveHttpProtocolFromAttributes = true;
	xhtmlMinificationSettings.RemoveHttpsProtocolFromAttributes = true;
	xhtmlMinificationManager.CssMinifierFactory = new YuiCssMinifierFactory();
	xhtmlMinificationManager.JsMinifierFactory = new YuiJsMinifierFactory();

	IXmlMinificationManager xmlMinificationManager = XmlMinificationManager.Current;
	XmlMinificationSettings xmlMinificationSettings = xmlMinificationManager.MinificationSettings;
	xmlMinificationSettings.CollapseTagsWithoutContent = true;
	...
}
```