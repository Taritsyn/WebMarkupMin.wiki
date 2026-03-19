CSS minifiers are used in HTML and XHTML minifiers for minification of embedded and inline CSS code. Be a CSS minifier can any class, that implements the <code title="WebMarkupMin.Core.ICssMinifier">ICssMinifier</code> interface.

## Mads Kristensen's CSS Minifier
<code title="WebMarkupMin.Core.KristensenCssMinifier">KristensenCssMinifier</code> class implements a simple CSS minifier based on the Mads Kristensen's [Efficient stylesheet minifier](https://www.madskristensen.net/blog/efficient-stylesheet-minification-in-c/).
When creating an instance of the <code>KristensenCssMinifier</code> class, we can pass a minification settings through the constructor:
```csharp
var cssSettings = new KristensenCssMinificationSettings
{
    RemoveRedundantSelectors = true,
    RemoveUnitsFromZeroValues = true
})
var cssMinifier = new KristensenCssMinifier(cssSettings);
```
And now let's consider in detail properties of the <code title="WebMarkupMin.Core.KristensenCssMinificationSettings">KristensenCssMinificationSettings</code> class:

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
            <td><code>RemoveRedundantSelectors</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>
                Flag for whether to remove redundant selectors (e.g. <code>a#btnResetPassword</code> → <code>#btnResetPassword</code>).
            </td>
        </tr>
        <tr valign="top">
            <td><code>RemoveTrailingSemicolons</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>true</code></td>
            <td>
                Flag for whether to remove trailing semicolons after the last declarations.
            </td>
        </tr>
        <tr valign="top">
            <td><code>RemoveUnitsFromZeroValues</code></td>
            <td><code title="System.Boolean">Boolean</code></td>
            <td><code>false</code></td>
            <td>
                <p>Flag for whether to remove units from zero values.</p>
                <p>Units to be removed: <code>px</code>, <code>pt</code>, <code>pc</code>, <code>cm</code>, <code>mm</code>, <code>in</code>, <code>em</code>, <code>ex</code>, <code>ch</code>, <code>rem</code>, <code>vw</code>, <code>vh</code>, <code>vmin</code> and <code>vmax</code>.</p>
                <p>If in your code declares custom properties (variables) or calls the following functions: <code>min</code>, <code>max</code>, <code>clamp</code> and <code>calc</code>, then it is recommended to disable this setting.</p>
            </td>
        </tr>
    </tbody>
</table>

## Null CSS Minifier
If in your HTML/XHTML code is missing embedded or inline CSS code, you can use instead of the real CSS minifier the stub in the form of <code title="WebMarkupMin.Core.NullCssMinifier">NullCssMinifier</code> class. This will allow you to save memory.