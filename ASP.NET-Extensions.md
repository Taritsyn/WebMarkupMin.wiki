Prior to WebMarkupMin version 2.0, configuring of ASP.NET extensions were made by using the `Web.config` file.
Now during configuration instead of the declarative approach (using the configuration file) is used in the imperative approach (using the program code).

The rejection of the declarative approach was due to the following reasons:

1. Microsoft for several years, uses an imperative approach for configuration of individual parts of ASP.NET (for example, Web API or [Web Optimization Framework](http://aspnetoptimization.codeplex.com/)).
2. ASP.NET Core has only limited support of `Web.config` files (mainly for integration with IIS).

Extensions for ASP.NET 4.X and ASP.NET Core use different configuration models.
In ASP.NET 4.X configuring of extensions are made through special classes: <code title="WebMarkupMin.AspNet4.Common.WebMarkupMinConfiguration">WebMarkupMinConfiguration</code>, <code title="WebMarkupMin.AspNet4.Common.HtmlMinificationManager">HtmlMinificationManager</code>, <code title="WebMarkupMin.AspNet4.Common.XhtmlMinificationManager">XhtmlMinificationManager</code>, <code title="WebMarkupMin.AspNet4.Common.XmlMinificationManager">XmlMinificationManager</code> and <code title="WebMarkupMin.AspNet4.Common.HttpCompressionManager">HttpCompressionManager</code>.
In ASP.NET Core configuration of extension is based on the [Options](https://github.com/aspnet/Options "Microsoft.Extensions.Options") framework and using the following classes: <code title="WebMarkupMin.AspNetCoreLatest.WebMarkupMinOptions">WebMarkupMinOptions</code>, <code title="WebMarkupMin.AspNetCoreLatest.HtmlMinificationOptions">HtmlMinificationOptions</code>, <code title="WebMarkupMin.AspNetCoreLatest.XhtmlMinificationOptions">XhtmlMinificationOptions</code>, <code title="WebMarkupMin.AspNetCoreLatest.XmlMinificationOptions">XmlMinificationOptions</code> and <code title="WebMarkupMin.AspNetCoreLatest.HttpCompressionOptions">HttpCompressionOptions</code>.
However, these configuration models have a lot in common.

## WebMarkupMin сommon configuration

<code title="WebMarkupMin.AspNet4.Common.WebMarkupMinConfiguration">WebMarkupMinConfiguration</code> and <code title="WebMarkupMin.AspNetCoreLatest.WebMarkupMinOptions">WebMarkupMinOptions</code> classes inherit <code title="WebMarkupMin.AspNet.Common.WebMarkupMinConfigurationBase">WebMarkupMinConfigurationBase</code> class, which has the following properties:

<table border="1">
	<thead>
		<tr valign="top">
			<th>Property name</th>
			<th>Data type</th>
			<th>Default value</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr valign="top">
			<td><code>DisableMinification</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to disable markup minification.
			</td>
		</tr>
		<tr valign="top">
			<td><code>DisableCompression</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to disable HTTP compression of content.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MaxResponseSize</code></td>
			<td><code title="System.Int32">Int32</code></td>
			<td><code>-1</code></td>
			<td>
				Maximum size of the response (in bytes), in excess of which disables the minification of markup. If this property is set equal to <code>-1</code>, then checking of the response size is not performed.
			</td>
		</tr>
		<tr valign="top">
			<td><code>DisablePoweredBy&shy;HttpHeaders</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to disable the <code>*-Minification-Powered-By</code> HTTP headers  (e.g. <code>X-HTML-Minification-Powered-By: WebMarkupMin</code>).
			</td>
		</tr>
	</tbody>
</table>

## Managers and options

All classes of markup minification and compression managers (and their options) have `IncludedPages` and `ExcludedPages` properties, that allow to include/exclude site pages from processing by corresponding markup minifier or compressor.
These properties are of type <code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code>, and by default contains the empty lists, i.e. by default filtering is disabled.

There are 3 built-in implementations of <code title="WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher">IUrlMatcher</code> interface:

 1. <code title="WebMarkupMin.AspNet.Common.UrlMatchers.ExactUrlMatcher">ExactUrlMatcher</code>. As a pattern used the URL (e.g., `new ExactUrlMatcher("/contact")`).
 2. <code title="WebMarkupMin.AspNet.Common.UrlMatchers.RegexUrlMatcher">RegexUrlMatcher</code>. As a pattern used a ECMAScript standard compliant regular expression (e.g., `new RegexUrlMatcher(@"^/minifiers/x(?:ht)?ml-minifier$")`).
 3. <code title="WebMarkupMin.AspNet.Common.UrlMatchers.WildcardUrlMatcher">WildcardUrlMatcher</code>. Used a pattern, that supports Wildcard syntax (e.g., `new WildcardUrlMatcher("/minifiers/x*ml-minifier")`). This syntax supports 2 special characters: `*` (match any number of any characters) and `?` (match exactly one character).

By default all of the above implementations of <code title="WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher">IUrlMatcher</code> interface during matching is not case-sensitive.
To change this behavior you need to pass to constructor of class as the second parameter value equals to `true` (e.g., `new ExactUrlMatcher("/Contact", true)`).

Starting with version 2.4.0, by default, only the `GET` requests are minified and compressed.
You can change this behavior by using the `SupportedHttpMethods` property:

```csharp
….SupportedHttpMethods = new HashSet<string> { "GET", "POST" };
```

### HTML minification manager and options

<code title="WebMarkupMin.AspNet4.Common.HtmlMinificationManager or WebMarkupMin.AspNetCoreLatest.HtmlMinificationManager">HtmlMinificationManager</code> and <code title="WebMarkupMin.AspNetCoreLatest.HtmlMinificationOptions">HtmlMinificationOptions</code> classes have the following common properties:

<table border="1">
	<thead>
		<tr valign="top">
			<th>Property name</th>
			<th>Data type</th>
			<th>Default value</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr valign="top">
			<td><code>MinificationSettings</code></td>
			<td><code title="WebMarkupMin.Core.HtmlMinificationSettings">HtmlMinification&shy;Settings</code></td>
			<td>Instance of <code title="WebMarkupMin.Core.HtmlMinificationSettings">HtmlMinification&shy;Settings</code> class</td>
			<td>
				HTML minification settings.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpStatusCodes</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;int&gt;">ISet&lt;int&gt;</code></td>
			<td><code>200</code></td>
			<td>
				List of supported HTTP status codes.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpMethods</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;string&gt;">ISet&lt;string&gt;</code></td>
			<td><code>GET</code></td>
			<td>
				List of supported HTTP methods.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedMediaTypes</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;string&gt;">ISet&lt;string&gt;</code></td>
			<td><code>text/html</code></td>
			<td>
				List of supported media types.
			</td>
		</tr>
		<tr valign="top">
			<td><code>IncludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to include pages to processing by HTML minifier.
			</td>
		</tr>
		<tr valign="top">
			<td><code>ExcludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to exclude pages from processing by HTML minifier.
			</td>
		</tr>
		<tr valign="top">
			<td><code>GenerateStatistics</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to allow generate minification statistics (available through the logger).
			</td>
		</tr>
		<tr valign="top">
			<td><code>CssMinifierFactory</code></td>
			<td><code title="WebMarkupMin.Core.ICssMinifierFactory">ICssMinifierFactory</code></td>
			<td>Instance of <code title="WebMarkupMin.Core.KristensenCssMinifierFactory">KristensenCss&shy;MinifierFactory</code> class</td>
			<td>
				CSS minifier factory.
			</td>
		</tr>
		<tr valign="top">
			<td><code>JsMinifierFactory</code></td>
			<td><code title="WebMarkupMin.Core.IJsMinifierFactory">IJsMinifierFactory</code></td>
			<td>Instance of <code title="WebMarkupMin.Core.CrockfordJsMinifierFactory">CrockfordJs&shy;MinifierFactory</code> class</td>
			<td>
				JS minifier factory.
			</td>
		</tr>
	</tbody>
</table>

### XHTML minification manager and options

<code title="WebMarkupMin.AspNet4.Common.XhtmlMinificationManager or WebMarkupMin.AspNetCoreLatest.XhtmlMinificationManager">XhtmlMinificationManager</code> and <code title="WebMarkupMin.AspNetCoreLatest.XhtmlMinificationOptions">XhtmlMinificationOptions</code> classes have the following common properties:

<table border="1">
	<thead>
		<tr valign="top">
			<th>Property name</th>
			<th>Data type</th>
			<th>Default value</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr valign="top">
			<td><code>MinificationSettings</code></td>
			<td><code title="WebMarkupMin.Core.XhtmlMinificationSettings">XhtmlMinification&shy;Settings</code></td>
			<td>Instance of <code title="WebMarkupMin.Core.XhtmlMinificationSettings">XhtmlMinification&shy;Settings</code> class</td>
			<td>
				XHTML minification settings.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpStatusCodes</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;int&gt;">ISet&lt;int&gt;</code></td>
			<td><code>200</code></td>
			<td>
				List of supported HTTP status codes.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpMethods</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;string&gt;">ISet&lt;string&gt;</code></td>
			<td><code>GET</code></td>
			<td>
				List of supported HTTP methods.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedMediaTypes</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;string&gt;">ISet&lt;string&gt;</code></td>
			<td><code>text/html</code>, <code>application/xhtml+xml</code></td>
			<td>
				List of supported media types.
			</td>
		</tr>
		<tr valign="top">
			<td><code>IncludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to include pages to processing by XHTML minifier.
			</td>
		</tr>
		<tr valign="top">
			<td><code>ExcludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to exclude pages from processing by XHTML minifier.
			</td>
		</tr>
		<tr valign="top">
			<td><code>GenerateStatistics</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to allow generate minification statistics (available through the logger).
			</td>
		</tr>
		<tr valign="top">
			<td><code>CssMinifierFactory</code></td>
			<td><code title="WebMarkupMin.Core.ICssMinifierFactory">ICssMinifierFactory</code></td>
			<td>Instance of <code title="WebMarkupMin.Core.KristensenCssMinifierFactory">KristensenCss&shy;MinifierFactory</code> class</td>
			<td>
				CSS minifier factory.
			</td>
		</tr>
		<tr valign="top">
			<td><code>JsMinifierFactory</code></td>
			<td><code title="WebMarkupMin.Core.IJsMinifierFactory">IJsMinifierFactory</code></td>
			<td>Instance of <code title="WebMarkupMin.Core.CrockfordJsMinifierFactory">CrockfordJs&shy;MinifierFactory</code> class</td>
			<td>
				JS minifier factory.
			</td>
		</tr>
	</tbody>
</table>

### XML minification manager and options

<code title="WebMarkupMin.AspNet4.Common.XmlMinificationManager or WebMarkupMin.AspNetCoreLatest.XmlMinificationManager">XmlMinificationManager</code> and <code title="WebMarkupMin.AspNetCoreLatest.XmlMinificationOptions">XmlMinificationOptions</code> classes have the following common properties:

<table border="1">
	<thead>
		<tr valign="top">
			<th>Property name</th>
			<th>Data type</th>
			<th>Default value</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr valign="top">
			<td><code>MinificationSettings</code></td>
			<td><code title="WebMarkupMin.Core.XmlMinificationSettings">XmlMinification&shy;Settings</code></td>
			<td>Instance of <code title="WebMarkupMin.Core.XmlMinificationSettings">XmlMinification&shy;Settings</code> class</td>
			<td>
				XML minification settings.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpStatusCodes</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;int&gt;">ISet&lt;int&gt;</code></td>
			<td><code>200</code></td>
			<td>
				List of supported HTTP status codes.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpMethods</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;string&gt;">ISet&lt;string&gt;</code></td>
			<td><code>GET</code></td>
			<td>
				List of supported HTTP methods.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedMediaTypes</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;string&gt;">ISet&lt;string&gt;</code></td>
			<td>
				<code>application/xml</code>, <code>text/xml</code>, <code>application/xml-dtd</code>, <code>application/xslt+xml</code>, <code>application/rss+xml</code>, <code>application/atom+xml</code>, <code>application/rdf+xml</code>, <code>application/soap+xml</code>, <code>application/wsdl+xml</code>, <code>image/svg+xml</code>, <code>application/mathml+xml</code>, <code>application/voicexml+xml</code>, <code>application/srgs+xml</code>
			</td>
			<td>
				List of supported media types.
			</td>
		</tr>
		<tr valign="top">
			<td><code>IncludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to include pages to processing by XML minifier.
			</td>
		</tr>
		<tr valign="top">
			<td><code>ExcludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to exclude pages from processing by XML minifier.
			</td>
		</tr>
		<tr valign="top">
			<td><code>GenerateStatistics</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to allow generate minification statistics (available through the logger).
			</td>
		</tr>
	</tbody>
</table>

### HTTP compression manager and options

<code title="WebMarkupMin.AspNet4.Common.HttpCompressionManager or WebMarkupMin.AspNetCoreLatest.HttpCompressionManager">HttpCompressionManager</code> and <code title="WebMarkupMin.AspNetCoreLatest.HttpCompressionOptions">HttpCompressionOptions</code> classes have the following common properties:

<table border="1">
	<thead>
		<tr valign="top">
			<th>Property name</th>
			<th>Data type</th>
			<th>Default value</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr valign="top">
			<td><code>CompressorFactories</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.Compressors.ICompressorFactory&gt;">IList&lt;ICompressorFactory&gt;</code></td>
			<td>
				Instance of <code title="WebMarkupMin.AspNet.Common.Compressors.GZipCompressorFactory">GZipCompressorFactory</code> class,<br>
				Instance of <code title="WebMarkupMin.AspNet.Common.Compressors.DeflateCompressorFactory">DeflateCompressorFactory</code> class
			</td>
			<td>
				List of HTTP compressor factories. Position of factory instance in the list determines the priority of compression algorithm.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpStatusCodes</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;int&gt;">ISet&lt;int&gt;</code></td>
			<td><code>200</code></td>
			<td>
				List of supported HTTP status codes.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedHttpMethods</code></td>
			<td><code title="System.Collections.Generic.ISet&lt;string&gt;">ISet&lt;string&gt;</code></td>
			<td><code>GET</code></td>
			<td>
				List of supported HTTP methods.
			</td>
		</tr>
		<tr valign="top">
			<td><code>SupportedMediaType&shy;Predicate</code></td>
			<td><code title="System.Func&lt;string, bool&gt;">Func&lt;string, bool&gt;</code></td>
			<td><code>null</code></td>
			<td>
				The delegate that determines whether the media-type is supported.
				If the delegate is not specified, then to check the media-type uses a <code>IsTextBasedMediaType</code> method of <code title="WebMarkupMin.AspNet.Common.Helpers.MediaTypeHelpers">MediaTypeHelpers</code> class.
			</td>
		</tr>
		<tr valign="top">
			<td><code>IncludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to include pages to processing by compressor.
			</td>
		</tr>
		<tr valign="top">
			<td><code>ExcludedPages</code></td>
			<td><code title="System.Collections.Generic.IList&lt;WebMarkupMin.AspNet.Common.UrlMatchers.IUrlMatcher&gt;">IList&lt;IUrlMatcher&gt;</code></td>
			<td>Empty list</td>
			<td>
				List of URL matchers, which is used to exclude pages from processing by compressor.
			</td>
		</tr>
	</tbody>
</table>

<code title="WebMarkupMin.AspNet4.Common.HttpCompressionManager or WebMarkupMin.AspNetCoreLatest.HttpCompressionManager">HttpCompressionManager</code> class is responsible for compression of text content by using the GZip, Deflate, Brotli (.NET Core App 3.0 or higher) or Zstd (.NET 11 or higher) algorithm.
Decision about which algorithm to use depends on the value of `Accept-Encoding` HTTP header.
If browser supports both algorithms, then preference is given to algorithm, which is higher in the list (value of `CompressorFactories` property).
Furthermore, you can use a Brotli and Zstd (Zstandard) compression algorithms even in old versions of ASP.NET by installing the appropriate modules: [WebMarkupMin.AspNet.Brotli](https://www.nuget.org/packages/WebMarkupMin.AspNet.Brotli/) and [WebMarkupMin.AspNet.Zstd](https://www.nuget.org/packages/WebMarkupMin.AspNet.Zstd/).

In principle, you have the possibility to use other compression algorithms.
To do this, you need to write your own implementations of the <code title="WebMarkupMin.AspNet.Common.Compressors.ICompressor">ICompressor</code> and <code title="WebMarkupMin.AspNet.Common.Compressors.ICompressorFactory">ICompressorFactory</code> interfaces.
After that add an instance of the implemented factory to top of the list, which is defined in `CompressorFactories` property.