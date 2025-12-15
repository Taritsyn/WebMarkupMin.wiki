HTML Minifier produces minification of HTML and XHTML code. As a result of minification on the output we get valid HTML code.

Consider a simple example of usage of the HTML Minifier:

```csharp
using System;
using System.Collections.Generic;

using WebMarkupMin.Core;

namespace WebMarkupMin.Sample.ConsoleApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            const string htmlInput = @"<!DOCTYPE html>
<html>
    <head>
        <meta charset=""utf-8"" />
        <title>The test document</title>
        <link href=""favicon.ico"" rel=""shortcut icon"" type=""image/x-icon"" />
        <meta name=""viewport"" content=""width=device-width"" />
        <link rel=""stylesheet"" type=""text/css"" href=""/Content/Site.css"" />
    </head>
    <body>
        <p>Lorem ipsum dolor sit amet...</p>

        <script src=""http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.9.1.min.js""></script>
        <script>
            (window.jquery) || document.write('<script src=""/Scripts/jquery-1.9.1.min.js""><\/script>');
        </script>
    </body>
</html>";

            var htmlMinifier = new HtmlMinifier();

            MarkupMinificationResult result = htmlMinifier.Minify(htmlInput,
                generateStatistics: true);
            if (result.Errors.Count == 0)
            {
                MinificationStatistics statistics = result.Statistics;
                if (statistics != null)
                {
                    Console.WriteLine("Original size: {0:N0} Bytes",
                        statistics.OriginalSize);
                    Console.WriteLine("Minified size: {0:N0} Bytes",
                        statistics.MinifiedSize);
                    Console.WriteLine("Saved: {0:N2}%",
                        statistics.SavedInPercent);
                }
                Console.WriteLine("Minified content:{0}{0}{1}",
                    Environment.NewLine, result.MinifiedContent);
            }
            else
            {
                IList<MinificationErrorInfo> errors = result.Errors;

                Console.WriteLine("Found {0} error(s):", errors.Count);
                Console.WriteLine();

                foreach (var error in errors)
                {
                    Console.WriteLine("Line {0}, Column {1}: {2}",
                        error.LineNumber, error.ColumnNumber, error.Message);
                    Console.WriteLine();
                }
            }
        }
    }
}
```

First we create an instance of the <code title="WebMarkupMin.Core.HtmlMinifier">HtmlMinifier</code> class, and then call its the `Minify` method with the following parameters: first parameter contains HTML code, and second - flag for whether to allow generate minification statistics (default value - `false`, because generation of statistics requires time and additional resources). `Minify` method returns an object of the <code title="WebMarkupMin.Core.MarkupMinificationResult">MarkupMinificationResult</code> type, which has the following properties:

* `MinifiedContent` - minified HTML code;
* `Errors` - list of errors, that occurred during minification;
* `Warnings` - list of warnings about the problems, which were found during minification;
* `Statistics` - statistical information about minified code.

If list of errors is empty, then print minification statistics and minified code to the console, otherwise print error information to the console.

Consider an example of a more advanced usage of the HTML Minifier:

```csharp
using System;
using System.Collections.Generic;
using System.Text;

using WebMarkupMin.Core;
using WebMarkupMin.Core.Loggers;

namespace WebMarkupMin.Sample.ConsoleApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            const string htmlInput = @"<!DOCTYPE html>
<html>
    <head>
        <meta charset=""utf-8"" />
        <title>The test document</title>
        <link href=""favicon.ico"" rel=""shortcut icon"" type=""image/x-icon"" />
        <meta name=""viewport"" content=""width=device-width"" />
        <link rel=""stylesheet"" type=""text/css"" href=""/Content/Site.css"" />
    </head>
    <body>
        <p>Lorem ipsum dolor sit amet...</p>

        <script src=""http://ajax.aspnetcdn.com/ajax/jQuery/jquery-1.9.1.min.js""></script>
        <script>
            (window.jquery) || document.write('<script src=""/Scripts/jquery-1.9.1.min.js""><\/script>');
        </script>
    </body>
</html>";

            var settings = new HtmlMinificationSettings();
            var cssMinifier = new KristensenCssMinifier();
            var jsMinifier = new CrockfordJsMinifier();
            var logger = new NullLogger();

            var htmlMinifier = new HtmlMinifier(settings, cssMinifier,
                jsMinifier, logger);

            MarkupMinificationResult result = htmlMinifier.Minify(htmlInput,
                fileContext: string.Empty,
                encoding: Encoding.GetEncoding(0),
                generateStatistics: false);
            if (result.Errors.Count == 0)
            {
                Console.WriteLine("Minified content:{0}{0}{1}",
                    Environment.NewLine, result.MinifiedContent);
            }
            else
            {
                IList<MinificationErrorInfo> errors = result.Errors;

                Console.WriteLine("Found {0:N0} error(s):", errors.Count);
                Console.WriteLine();

                foreach (var error in errors)
                {
                    Console.WriteLine("Line {0}, Column {1}: {2}",
                        error.LineNumber, error.ColumnNumber, error.Message);
                    Console.WriteLine();
                }
            }
        }
    }
}
```

When creating an instance of the <code title="WebMarkupMin.Core.HtmlMinifier">HtmlMinifier</code> class, we pass through the constructor: HTML minification settings, CSS minifier, JS minifier and logger. In the `Minify` method passed another two additional parameters:

* `fileContext`. Can contain a path to the file or URL of the web page. The value of this parameter is used when logging.
* `encoding`. Contains a text encoding, which is used in the minification process and statistics generation.

The values of parameters in the above code correspond to the default values.

And now let's consider in detail properties of the <code title="WebMarkupMin.Core.HtmlMinificationSettings">HtmlMinificationSettings</code> class:

<table border="1" style="font-size: 0.7em">
	<thead>
		<tr valign="top">
			<th>Property name</th>
			<th>Data&nbsp;type</th>
			<th>Default value</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr valign="top">
			<td><code>WhitespaceMinificationMode</code></td>
			<td><code title="WebMarkupMin.Core.WhitespaceMinificationMode">WhitespaceMinificationMode</code> enumeration</td>
			<td><code>Medium</code></td>
			<td>
				Whitespace minification mode. Can take the following values:
				<ul>
					<li><code>None</code>. Keep whitespace.</li>
					<li><code>Safe</code>. Safe whitespace minification: removes whitespace characters from top and bottom of HTML document; multiple whitespace characters are replaced by a single space; removes all leading and trailing whitespace characters from DOCTYPE declaration; removes all leading and trailing whitespace characters from outer and inner contents of invisible tags (<code>html</code>, <code>head</code>, <code>body</code>, <code>meta</code>, <code>link</code>, <code>script</code>, etc.); removes unnecessary leading and trailing whitespace characters from outer contents of non-independent tags (<code>li</code>, <code>dt</code>, <code>dd</code>, <code>rb</code>, <code>rtc</code>, <code>rt</code>, <code>rp</code>, <code>option</code>, <code>tr</code>, <code>td</code>, <code>th</code>, etc.).</li>
					<li><code>Medium</code>. Medium whitespace minification: executes all operations of the safe whitespace minification + removes all leading and trailing whitespace characters from outer and internal contents of block-level tags.</li>
					<li><code>Aggressive</code>. Aggressive whitespace minification: executes all operations of the medium whitespace minification + removes all leading and trailing whitespace characters from internal contents of inline and inline-block tags.</li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>PreserveNewLines</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to collapse whitespace to one newline string when whitespace contains a newline.
			</td>
		</tr>
		<tr valign="top">
			<td><code>NewLineStyle</code></td>
			<td><code title="WebMarkupMin.Core.NewLineStyle">NewLineStyle</code> enumeration</td>
			<td><code>Auto</code></td>
			<td>
				Style of the newline. Can take the following values:
				<ul>
					<li><code>Auto</code>. Auto-detect style for newline based on the source input.</li>
					<li><code>Native</code>. CRLF in Windows, LF on other platforms.</li>
					<li><code>Windows</code>. Force the Windows style for newline (CRLF).</li>
					<li><code>Mac</code>. Force the Macintosh style for newline (CR).</li>
					<li><code>Unix</code>. Force the Unix style for newline (LF).</li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveHtmlComments</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove all HTML comments, except conditional, noindex, KnockoutJS containerless comments, AngularJS 1.X comment directives, React DOM component comments and Blazor markers.
			</td>
		</tr>
		<tr valign="top">
			<td><code>PreservableHtmlCommentList</code></td>
			<td><code title="System.String">String</code></td>
			<td>Empty string</td>
			<td>
				Comma-separated list of string representations of simple regular expressions, that define what HTML comments can not be removed (e.g. <code>"/^\s*saved from url=\(\d+\)/i, /^\/?\$$/, /^[\[\]]$/"</code>).
				Simple regular expressions somewhat similar to the ECMAScript regular expression literals. There are two varieties of the simple regular expressions:
				<ul>
					<li><code>/pattern/</code></li>
					<li><code>/pattern/i</code></li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveHtmlComments&shy;FromScriptsAndStyles</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove HTML comments from <code>script</code> and <code>style</code> tags.
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveCdataSections&shy;FromScriptsAndStyles</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove CDATA sections from <code>script</code> and <code>style</code> tags.
			</td>
		</tr>
		<tr valign="top">
			<td><code>UseShortDoctype</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to replace existing document type declaration by short declaration - <code>&lt;!DOCTYPE html&gt;</code>.
			</td>
		</tr>
		<tr valign="top">
			<td><code>CustomShortDoctype</code></td>
			<td><code title="System.String">String</code></td>
			<td>Empty string</td>
			<td>
				Custom short DOCTYPE (e.g. <code>&lt;!DOCTYPE HTML&gt;</code>, <code>&lt;!doctype html&gt;</code>, or <code>&lt;!doctypehtml&gt;</code>).
			</td>
		</tr>
		<tr valign="top">
			<td><code>PreserveCase</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to preserve case of tag and attribute names (useful for Angular 2 templates).
			</td>
		</tr>
		<tr valign="top">
			<td><code>UseMetaCharsetTag</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to replace <code>&lt;meta http-equiv="content-type" content="text/html; charset=&hellip;"&gt;</code> tag by <code>&lt;meta charset="&hellip;"&gt;</code> tag
			</td>
		</tr>
		<tr valign="top">
			<td><code>EmptyTagRenderMode</code></td>
			<td><code title="WebMarkupMin.Core.HtmlEmptyTagRenderMode">HtmlEmptyTagRenderMode</code> enumeration</td>
			<td><code>NoSlash</code></td>
			<td>
				Render mode of HTML empty tag. Can take the following values:
				<ul>
					<li><code>NoSlash</code>. Without slash (for example, <code>&lt;br&gt;</code>).</li>
					<li><code>Slash</code>. With slash (for example, <code>&lt;br/&gt;</code>).</li>
					<li><code>SpaceAndSlash</code>. With space and slash (for example, <code>&lt;br /&gt;</code>).</li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveOptionalEndTags</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove optional end tags (<code>html</code>, <code>head</code>, <code>body</code>, <code>p</code>, <code>li</code>, <code>dt</code>, <code>dd</code>, <code>rb</code>, <code>rtc</code>, <code>rt</code>, <code>rp</code>, <code>optgroup</code>, <code>option</code>, <code>colgroup</code>, <code>thead</code>, <code>tfoot</code>, <code>tbody</code>, <code>tr</code>, <code>th</code> and <code>td</code>).
			</td>
		</tr>
		<tr valign="top">
			<td><code>PreservableOptionalTagList</code></td>
			<td><code title="System.String">String</code></td>
			<td>Empty string</td>
			<td>
				Comma-separated list of names of optional tags, which should not be removed (e.g. <code>"li, rb, rtc, rt, rp"</code>).
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveTagsWithoutContent</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to remove tags without content, except for <code>textarea</code>, <code>option</code>, <code>tr</code>, <code>th</code> and <code>td</code> tags, and tags with <code>class</code>, <code>id</code>, <code>name</code>, <code>role</code>, <code>src</code> and custom attributes.
			</td>
		</tr>
		<tr valign="top">
			<td><code>CollapseBooleanAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove values from boolean attributes (for example, <code>checked="checked"</code> is transforms to <code>checked</code>).
			</td>
		</tr>
		<tr valign="top">
			<td><code>AttributeQuotesStyle</code></td>
			<td><code title="WebMarkupMin.Core.HtmlAttributeQuotesStyle">HtmlAttributeQuotesStyle</code> enumeration</td>
			<td><code>Auto</code></td>
			<td>
				Style of the HTML attribute quotes. Can take the following values:
				<ul>
					<li><code>Auto</code>. Auto-detect style for attribute quotes based on the source input.</li>
					<li><code>Optimal</code>. Optimal style for attribute quotes based on the attribute value.</li>
					<li><code>Single</code>. Single quotes.</li>
					<li><code>Double</code>. Double quotes.</li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>AttributeQuotesRemovalMode</code></td>
			<td><code title="WebMarkupMin.Core.HtmlAttributeQuotesRemovalMode">HtmlAttributeQuotesRemovalMode</code> enumeration</td>
			<td><code>Html5</code></td>
			<td>
				HTML attribute quotes removal mode. Can take the following values:
				<ul>
					<li><code>KeepQuotes</code>. Keep quotes.</li>
					<li><code>Html4</code>. Removes a quotes in accordance with standard HTML 4.X.</li>
					<li><code>Html5</code>. Removes a quotes in accordance with standard HTML5.</li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveEmptyAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove attributes, which have empty value (valid attributes are: <code>class</code>, <code>id</code>, <code>name</code>, <code>style</code>, <code>title</code>, <code>lang</code>, event attributes, <code>action</code> attribute of <code>form</code> tag and <code>value</code> attribute of <code>input</code> tag).
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveRedundantAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				<ul>
					<li><code>&lt;a id="&hellip;" <strong>name="&hellip;"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;area <strong>shape="rect"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;button <strong>type="submit"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;form <strong>autocomplete="on"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;form <strong>enctype="application/x-www-form-urlencoded"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;form <strong>method="get"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;img <strong>decoding="auto"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;input <strong>type="text"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;script src="&hellip;" <strong>charset="&hellip;"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;script <strong>language="javascript"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;textarea <strong>wrap="soft"</strong> &hellip;&gt;</code></li>
					<li><code>&lt;track <strong>kind="subtitles"</strong> &hellip;&gt;</code></li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveJsTypeAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove <code>type="text/javascript"</code> attributes from <code>script</code> tags.
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveCssTypeAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove <code>type="text/css"</code> attributes from <code>style</code> and <code>link</code> tags.
			</td>
		</tr>
		<tr valign="top">
			<td><code>PreservableAttributeList</code></td>
			<td><code title="System.String">String</code></td>
			<td>Empty string</td>
			<td>
				Comma-separated list of string representations of attribute expressions, that define what attributes can not be removed (e.g. <code>"form[method=get i], input[type], [xmlns]"</code>).
				Attribute expressions somewhat similar to the CSS Attribute Selectors. There are six varieties of the attribute expressions:
				<ul>
					<li><code>[attrName]</code></li>
					<li><code>tagName[attrName]</code></li>
					<li><code>[attrName=attrValue]</code></li>
					<li><code>tagName[attrName=attrValue]</code></li>
					<li><code>[attrName=attrValue i]</code></li>
					<li><code>tagName[attrName=attrValue i]</code></li>
				</ul>
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveHttpProtocol&shy;FromAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to remove the HTTP protocol portion (<code>http:</code>) from URI-based attributes (tags marked with <code>rel="external"</code> are skipped).
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveHttpsProtocol&shy;FromAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to remove the HTTPS protocol portion (<code>https:</code>) from URI-based attributes (tags marked with <code>rel="external"</code> are skipped).
			</td>
		</tr>
		<tr valign="top">
			<td><code>RemoveJsProtocol&shy;FromAttributes</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove the <code>javascript:</code> pseudo-protocol portion from event attributes.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MinifyEmbeddedCssCode</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to minify CSS code in <code>style</code> tags.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MinifyInlineCssCode</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to minify CSS code in <code>style</code> attributes.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MinifyEmbeddedJsCode</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to minify JS code in <code>script</code> tags.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MinifyInlineJsCode</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to minify JS code in event attributes and hyperlinks with <code>javascript:</code> pseudo-protocol.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MinifyEmbeddedJsonData</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to minify JSON data in <code>script</code> tags with <code>application/json</code>, <code>application/ld+json</code>, <code>importmap</code> and <code>speculationrules</code> types.
			</td>
		</tr>
		<tr valign="top">
			<td><code>ProcessableScriptTypeList</code></td>
			<td><code title="System.String">String</code></td>
			<td><code>&quot;text/html&quot;</code></td>
			<td>
				Comma-separated list of types of <code>script</code> tags, that are processed by minifier (e.g. <code>"text/html, text/ng-template"</code>). Currently only supported the KnockoutJS, Kendo UI MVVM and AngularJS 1.X views.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MinifyKnockout&shy;BindingExpressions</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to minify the KnockoutJS binding expressions in <code>data-bind</code> attributes and containerless comments.
			</td>
		</tr>
		<tr valign="top">
			<td><code>MinifyAngular&shy;BindingExpressions</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to minify the AngularJS 1.X binding expressions in Mustache-style tags (<code>{{}}</code>) and directives.
			</td>
		</tr>
		<tr valign="top">
			<td><code>CustomAngularDirectiveList</code></td>
			<td><code title="System.String">String</code></td>
			<td>Empty string</td>
			<td>
				Comma-separated list of names of custom AngularJS 1.X directives (e.g. <code>"myDir, btfCarousel"</code>), that contain expressions. If value of the <code>MinifyAngularBindingExpressions</code> property equal to <code>true</code>, then the expressions in custom directives will be minified.
			</td>
		</tr>
	</tbody>
</table>