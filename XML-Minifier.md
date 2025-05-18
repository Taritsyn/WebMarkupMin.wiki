XML Minifier produces minification of XML code.

Consider a simple example of usage of the XML Minifier:

```csharp
using System;
using System.Collections.Generic;

using WebMarkupMin.Core;

namespace WebMarkupMin.Sample.ConsoleApplication
{
    class Program
    {
        private static void Main(string[] args)
        {
            const string xmlInput = @"<?xml version=""1.0"" encoding=""utf-8"" standalone=""yes""?>
<urlset xmlns=""http://www.sitemaps.org/schemas/sitemap/0.9"">
    <url>
        <loc>https://webmarkupmin.bsite.net/</loc>
        <changefreq>hourly</changefreq>
        <priority>0.9</priority>
    </url>
    <url>
        <loc>https://webmarkupmin.bsite.net/minifiers</loc>
        <changefreq>daily</changefreq>
        <priority>0.7</priority>
    </url>
    <url>
        <loc>https://webmarkupmin.bsite.net/change-log</loc>
        <changefreq>daily</changefreq>
        <priority>0.8</priority>
    </url>
    <url>
        <loc>https://webmarkupmin.bsite.net/contact</loc>
        <changefreq>weekly</changefreq>
        <priority>0.4</priority>
    </url>
</urlset>";

            var xmlMinifier = new XmlMinifier();

            MarkupMinificationResult result = xmlMinifier.Minify(xmlInput,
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

The above code does not need any comment, because it is very similar to analogous example for the HTML Minifier.

Consider an example of a more advanced usage of the XML Minifier:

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
            const string xmlInput = @"<?xml version=""1.0"" encoding=""utf-8"" standalone=""yes""?>
<urlset xmlns=""http://www.sitemaps.org/schemas/sitemap/0.9"">
    <url>
        <loc>https://webmarkupmin.bsite.net/</loc>
        <changefreq>hourly</changefreq>
        <priority>0.9</priority>
    </url>
    <url>
        <loc>https://webmarkupmin.bsite.net/minifiers</loc>
        <changefreq>daily</changefreq>
        <priority>0.7</priority>
    </url>
    <url>
        <loc>https://webmarkupmin.bsite.net/change-log</loc>
        <changefreq>daily</changefreq>
        <priority>0.8</priority>
    </url>
    <url>
        <loc>https://webmarkupmin.bsite.net/contact</loc>
        <changefreq>weekly</changefreq>
        <priority>0.4</priority>
    </url>
</urlset>";

            var settings = new XmlMinificationSettings();
            var logger = new NullLogger();

            var xmlMinifier = new XmlMinifier(settings, logger);

            MarkupMinificationResult result = xmlMinifier.Minify(xmlInput,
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

This example is also very similar to analogous example for the HTML Minifier. Its main difference is that when you create an instance of the <code title="WebMarkupMin.Core.XmlMinifier">XmlMinifier</code> class, there is no need to pass CSS and JS minifiers to its constructor.

Let's consider in detail properties of the <code title="WebMarkupMin.Core.XmlMinificationSettings">XmlMinificationSettings</code> class:

<table border="1" style="font-size: 0.7em">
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
			<td><code>MinifyWhitespace</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to minify whitespace.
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
			<td><code>RemoveXmlComments</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to remove all XML comments.
			</td>
		</tr>
		<tr valign="top">
			<td><code>RenderEmptyTagsWithSpace</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to allow the inserting space before slash in empty tag.
			</td>
		</tr>
		<tr valign="top">
			<td><code>CollapseTagsWithoutContent</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to collapse tags without content (for example, <code>&lt;node&gt;&lt;/node&gt;</code> is transforms to <code>&lt;node/&gt;</code>).
			</td>
		</tr>
		<tr valign="top">
			<td><code>AttributeQuotesStyle</code></td>
			<td><code title="WebMarkupMin.Core.XmlAttributeQuotesStyle">XmlAttributeQuotesStyle</code> enumeration</td>
			<td><code>Auto</code></td>
			<td>
				Style of the XML attribute quotes. Can take the following values:
				<ul>
					<li><code>Auto</code>. Auto-detect style for attribute quotes based on the source input.</li>
					<li><code>Optimal</code>. Optimal style for attribute quotes based on the attribute value.</li>
					<li><code>Single</code>. Single quotes.</li>
					<li><code>Double</code>. Double quotes.</li>
				</ul>
			</td>
		</tr>
	</tbody>
</table>