//[kcef](../../../../index)/[dev.datlag.kcef](../../index.md)/[KCEFBuilder](../index.md)/[Settings](index.md)/[remoteDebuggingPort](remote-debugging-port.md)

# remoteDebuggingPort

[jvm]\
var [remoteDebuggingPort](remote-debugging-port): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

Set to a value between 1024 and 65535 to enable remote debugging on the specified port. For example, if 8080 is specified the remote debugging URL will be http: *localhost:8080. CEF can be remotely debugged from any CEF or Chrome browser window. Also configurable using the &quot;remote-debugging-port&quot; command-line switch.
