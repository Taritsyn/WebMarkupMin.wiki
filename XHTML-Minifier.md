XHTML Minifier produces minification of HTML and XHTML code. As a result of minification on the output we get code, that follows the rules of XHTML.

Work with the XHTML Minifier is very similar to working with the HTML Minifier, only difference is that instead of the <code title="WebMarkupMin.Core.HtmlMinifier">HtmlMinifier</code> and <code title="WebMarkupMin.Core.HtmlMinificationSettings">HtmlMinificationSettings</code> classes need to use the <code title="WebMarkupMin.Core.XhtmlMinifier">XhtmlMinifier</code> and <code title="WebMarkupMin.Core.XhtmlMinificationSettings">XhtmlMinificationSettings</code>.

Let's consider in detail properties of the <code title="WebMarkupMin.Core.XhtmlMinificationSettings">XhtmlMinificationSettings</code> class:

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
			<td><code>UseShortDoctype</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to replace existing document type declaration by short declaration - <code>&lt;!DOCTYPE html&gt;</code>.
			</td>
		</tr>
		<tr valign="top">
			<td><code>UseMetaCharsetTag</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to replace <code>&lt;meta http-equiv="content-type" content="text/html; charset=&hellip;" /&gt;</code> tag by <code>&lt;meta charset="&hellip;" /&gt;</code> tag
			</td>
		</tr>
		<tr valign="top">
			<td><code>RenderEmptyTagsWithSpace</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>true</code></td>
			<td>
				Flag for whether to allow the inserting space before slash in empty tags (for example, <code>true</code> - <code>&lt;br /&gt;</code>; <code>false</code> - <code>&lt;br/&gt;</code>).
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
				Flag for whether to remove redundant attributes:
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