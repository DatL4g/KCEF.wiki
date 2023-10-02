//[kcef](../../../../index)/[dev.datlag.kcef](../../index.md)/[KCEFBuilder](../index.md)/[Settings](index.md)/[persistSessionCookies](persist-session-cookies.md)

# persistSessionCookies

[jvm]\
var [persistSessionCookies](persist-session-cookies): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

To persist session cookies (cookies without an expiry date or validity interval) by default when using the global cookie manager set this value to true. Session cookies are generally intended to be transient and most Web browsers do not persist them. A |cache_path| value must also be specified to enable this feature. Also configurable using the &quot;persist-session-cookies&quot; command-line switch.
