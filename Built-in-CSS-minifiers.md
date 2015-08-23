CSS minifiers are used in HTML and XHTML minifiers for minification of embedded and inline CSS code. Be a CSS minifier can any class, that implements the <code title="WebMarkupMin.Core.ICssMinifier">ICssMinifier</code> interface.

## Mads Kristensen's CSS Minifier
<code title="WebMarkupMin.Core.KristensenCssMinifier">KristensenCssMinifier</code> class implements a simple CSS minifier based on the Mads Kristensen's [Efficient stylesheet minifier](http://madskristensen.net/post/Efficient-stylesheet-minification-in-C).

## Null CSS Minifier
If in your HTML/XHTML code is missing embedded or inline CSS code, you can use instead of the real CSS minifier the stub in the form of <code title="WebMarkupMin.Core.NullCssMinifier">NullCssMinifier</code> class. This will allow you to save memory.