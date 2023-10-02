//[kcef](../../../../index)/[dev.datlag.kcef](../../index.md)/[KCEFBuilder](../index.md)/[Settings](index.md)/[locale](locale.md)

# locale

[jvm]\
var [locale](locale): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?

The locale string that will be passed to Blink. If empty the default locale of &quot;en-US&quot; will be used. This value is ignored on Linux where locale is determined using environment variable parsing with the precedence order: LANGUAGE, LC_ALL, LC_MESSAGES and LANG. Also configurable using the &quot;lang&quot; command-line switch.
