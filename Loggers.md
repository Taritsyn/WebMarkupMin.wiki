Loggers can to record errors and warnings, that occur during the minification. Be a logger can any class, that implements the <code title="WebMarkupMin.Core.Loggers.ILogger">ILogger</code> interface or inherits the <code title="WebMarkupMin.Core.Loggers.LoggerBase">LoggerBase</code> class from the `WebMarkupMin.Core.Loggers` namespace.

## Throw Exception Logger
If during of minification an error occured, then the <code title="WebMarkupMin.Core.Loggers.ThrowExceptionLogger">ThrowExceptionLogger</code> class throws exception of the <code title="WebMarkupMin.Core.MarkupMinificationException">MarkupMinificationException</code> type.

## Null Logger
If you prefer to self-handle minification errors, you can use instead of the real logger the stub in the form of <code title="WebMarkupMin.Core.Loggers.NullLogger">NullLogger</code> class.