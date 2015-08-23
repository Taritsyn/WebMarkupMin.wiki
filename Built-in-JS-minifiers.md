JS minifiers are used in HTML and XHTML minifiers for minification of embedded and inline JS code. Be a JS minifier can any class, that implements the <code title="WebMarkupMin.Core.IJsMinifier">IJsMinifier</code> interface.

## Douglas Crockford's JS Minifier
<code title="WebMarkupMin.Core.CrockfordJsMinifier">CrockfordJsMinifier</code> class implements a simple JS minifier based on the Douglas Crockford's [JSMin](http://github.com/douglascrockford/JSMin).

## Null JS Minifier
If in your HTML/XHTML code is missing embedded or inline JS code, you can use instead of the real JS minifier the stub in the form of <code title="WebMarkupMin.Core.NullJsMinifier">NullJsMinifier</code> class. This will allow you to save memory.