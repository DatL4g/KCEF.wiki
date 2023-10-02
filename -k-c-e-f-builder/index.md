//[kcef](../../../index)/[dev.datlag.kcef](../index.md)/[KCEFBuilder](index.md)

# KCEFBuilder

[jvm]\
class [KCEFBuilder](index)

## Constructors

| | |
|---|---|
| [KCEFBuilder](-k-c-e-f-builder) | [jvm]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [Settings](-settings/index) | [jvm]<br>data class [Settings](-settings/index.md)(var cachePath: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var backgroundColor: CefSettings.ColorType? = null, var browserSubProcessPath: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var commandLineArgsDisabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, var cookieableSchemesExcludeDefaults: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, var cookieableSchemesList: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var javascriptFlags: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var locale: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var localesDirPath: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var logFile: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var logSeverity: [KCEFBuilder.Settings.LogSeverity](-settings/-log-severity/index.md) = LogSeverity.Default, var packLoadingDisabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, var persistSessionCookies: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, var remoteDebuggingPort: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) = 0, var resourcesDirPath: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var uncaughtExceptionStackSize: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) = 0, var userAgent: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var userAgentProduct: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, var windowlessRenderingEnabled: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = false, var noSandbox: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = scopeCatching {             JCefAppConfig.getInstance().cefSettings.no_sandbox         }.getOrNull() ?: CefSettings().no_sandbox) |

## Functions

| Name | Summary |
|---|---|
| [addArgs](add-args) | [jvm]<br>fun [addArgs](add-args.md)(vararg args: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [KCEFBuilder](index.md) |
| [args](args) | [jvm]<br>fun [args](args.md)(vararg args: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [KCEFBuilder](index.md) |
| [downloadBuffer](download-buffer) | [jvm]<br>fun [downloadBuffer](download-buffer.md)(size: [Number](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-number/index.html)): [KCEFBuilder](index.md) |
| [extractBuffer](extract-buffer) | [jvm]<br>fun [extractBuffer](extract-buffer.md)(size: [Number](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-number/index.html)): [KCEFBuilder](index.md) |
| [installDir](install-dir) | [jvm]<br>fun [installDir](install-dir.md)(dir: [File](https://docs.oracle.com/javase/8/docs/api/java/io/File.html)): [KCEFBuilder](index.md) |
| [progress](progress) | [jvm]<br>fun [progress](progress.md)(listener: [InitProgress](../-init-progress/index.md)): [KCEFBuilder](index.md)<br>fun [progress](progress.md)(builder: [InitProgress.Builder](../-init-progress/-builder/index.md).() -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)): [KCEFBuilder](index.md) |
| [release](release) | [jvm]<br>fun [release](release.md)(latest: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)): [KCEFBuilder](index.md)<br>fun [release](release.md)(tag: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [KCEFBuilder](index.md) |
| [settings](settings) | [jvm]<br>fun [settings](settings.md)(settings: [KCEFBuilder.Settings](-settings/index.md)): [KCEFBuilder](index.md)<br>fun [settings](settings.md)(builder: [KCEFBuilder.Settings](-settings/index.md).() -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)): [KCEFBuilder](index.md) |
