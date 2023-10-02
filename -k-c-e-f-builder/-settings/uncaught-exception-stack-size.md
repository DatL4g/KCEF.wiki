//[kcef](../../../../index)/[dev.datlag.kcef](../../index.md)/[KCEFBuilder](../index.md)/[Settings](index.md)/[uncaughtExceptionStackSize](uncaught-exception-stack-size.md)

# uncaughtExceptionStackSize

[jvm]\
var [uncaughtExceptionStackSize](uncaught-exception-stack-size): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

The number of stack trace frames to capture for uncaught exceptions. Specify a positive value to enable the CefV8ContextHandler:: OnUncaughtException() callback. Specify 0 (default value) and OnUncaughtException() will not be called. Also configurable using the &quot;uncaught-exception-stack-size&quot; command-line switch.
