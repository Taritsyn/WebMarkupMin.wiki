Loggers can to record errors and warnings, that occur during the minification. Be a logger can any class, that implements the `ILogger` interface or inherits the `LoggerBase` class.

## Throw Exception Logger
If during of minification an error occured, then the `ThrowExceptionLogger` class throws exception of the `MarkupMinificationException` type.

## Null Logger
If you prefer to self-handle minification errors, you can use instead of the real logger the stub in the form of `NullLogger` class.