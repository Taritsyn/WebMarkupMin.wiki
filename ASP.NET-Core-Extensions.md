Configuration of ASP.NET Core extensions are made through special classes: `WebMarkupMinOptions`, `HtmlMinificationOptions`, `XhtmlMinificationOptions`, `XmlMinificationOptions` and `HttpCompressionOptions`.

## WebMarkupMin options

`WebMarkupMinOptions` class in addition to properties, that inherited from  <code title="WebMarkupMin.AspNet.Common.WebMarkupMinConfigurationBase">WebMarkupMinConfigurationBase</code> class, also has its own properties:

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
			<td><code>AllowMinification&shy;InDevelopmentEnvironment</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to allow markup minification if the current hosting environment name is <code>Development</code>.
			</td>
		</tr>
		<tr valign="top">
			<td><code>AllowCompression&shy;InDevelopmentEnvironment</code></td>
			<td><code title="System.Boolean">Boolean</code></td>
			<td><code>false</code></td>
			<td>
				Flag for whether to allow HTTP compression of content if the current hosting environment name is <code>Development</code>.
			</td>
		</tr>
		<tr valign="top">
			<td><code>DefaultEncoding</code></td>
			<td><code title="System.Text.Encoding">Encoding</code></td>
			<td><code>Encoding.Default</code></td>
			<td>
				Default encoding that will be used if the content encoding could not be determined for the current HTTP response.
			</td>
		</tr>
	</tbody>
</table>

Further specifics of configuration depends on version of used framework.