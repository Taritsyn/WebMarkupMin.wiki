WebMarkupMin.AspNet4.Mvc package is suitable for use in web applications written in ASP.NET MVC versions 3, 4 and 5.

WebMarkupMin.AspNet4.Mvc contains 4 classes of action filters:

1. <code title="WebMarkupMin.AspNet4.Mvc.MinifyHtmlAttribute">MinifyHtmlAttribute</code>. Produces a minification of the action result by using the HTML minification manager.
2. <code title="WebMarkupMin.AspNet4.Mvc.MinifyXhtmlAttribute">MinifyXhtmlAttribute</code>. Produces a minification of the action result by using the XHTML minification manager. 
3. <code title="WebMarkupMin.AspNet4.Mvc.MinifyXmlAttribute">MinifyXmlAttribute</code>. Produces a minification of the action result by using the XML minification manager.
4. <code title="WebMarkupMin.AspNet4.Mvc.CompressContentAttribute">CompressContentAttribute</code>. Produces a HTTP compression of the action result with text content type by using the HTTP compression manager.

```csharp
…
using System.Web.Mvc;

using WebMarkupMin.AspNet4.Mvc;
…

namespace WebMarkupMin.Sample.AspNet4.Mvc4.Controllers
{
    public class HomeController : Controller
    {
        …
        [CompressContent]
        [MinifyHtml]
        [OutputCache(CacheProfile = "CacheCompressedContent5Minutes")]
        public ActionResult Index()
        {
            …
        }

        …

        [CompressContent]
        [MinifyXhtml]
        [OutputCache(CacheProfile = "CacheCompressedContent5Minutes")]
        public ActionResult Contact()
        {
            …
        }

        [CompressContent]
        [MinifyXml]
        [OutputCache(CacheProfile = "CacheCompressedContent5Minutes")]
        public ActionResult Sitemap()
        {
            …
        }
        …
    }
}
```

Because markup minification and HTTP compression require time and server resources, then we cache the result of their work by using <code title="System.Web.Mvc.OutputCacheAttribute">OutputCacheAttribute</code>.

Unlike older versions of WebMarkupMin, in version 2.X you can apply the action filters to controllers:

```csharp
…
using System.Web.Mvc;

using WebMarkupMin.AspNet4.Mvc;
…

namespace WebMarkupMin.Sample.AspNet4.Mvc4.Controllers
{
    [CompressContent]
    [MinifyHtml]
    [MinifyXml]
    …
    public class HomeController : Controller
    {
        …
    }
}
```

In addition, in version 2.X you can apply the action filters at the level of whole application. For this you need to edit the `App_Start/FilterConfig.cs` file as follows:

```csharp
using System.Web.Mvc;

using WebMarkupMin.AspNet4.Mvc;

namespace WebMarkupMin.Sample.AspNet4.Mvc4
{
    public class FilterConfig
    {
        public static void RegisterGlobalFilters(GlobalFilterCollection filters)
        {
            …
            filters.Add(new CompressContentAttribute());
            filters.Add(new MinifyHtmlAttribute());
            filters.Add(new MinifyXmlAttribute());
            …
        }
    }
}
```