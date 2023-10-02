//[kcef](../../../index)/[dev.datlag.kcef](../index.md)/[CefException](index.md)

# CefException

sealed class [CefException](index) : [Exception](https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html)

#### Inheritors

| |
|---|
| [Startup](-startup/index) |
| [UnsupportedPlatform](-unsupported-platform/index) |
| [InstallationDirectory](-installation-directory/index) |
| [InstallationLock](-installation-lock/index) |
| [UnsupportedPlatformPackage](-unsupported-platform-package/index) |
| [DownloadTempFile](-download-temp-file/index) |
| [Download](-download/index) |
| [BadArchive](-bad-archive/index) |
| [NotInitialized](-not-initialized/index) |
| [Disposed](-disposed/index) |
| [ApplicationRestartRequired](-application-restart-required/index) |
| [Error](-error/index) |

## Types

| Name | Summary |
|---|---|
| [ApplicationRestartRequired](-application-restart-required/index) | [jvm]<br>data object [ApplicationRestartRequired](-application-restart-required/index.md) : [CefException](index.md) |
| [BadArchive](-bad-archive/index) | [jvm]<br>data object [BadArchive](-bad-archive/index.md) : [CefException](index.md) |
| [Disposed](-disposed/index) | [jvm]<br>data object [Disposed](-disposed/index.md) : [CefException](index.md) |
| [Download](-download/index) | [jvm]<br>data object [Download](-download/index.md) : [CefException](index.md) |
| [DownloadTempFile](-download-temp-file/index) | [jvm]<br>data object [DownloadTempFile](-download-temp-file/index.md) : [CefException](index.md) |
| [Error](-error/index) | [jvm]<br>data class [Error](-error/index.md)(val exception: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)?) : [CefException](index.md) |
| [InstallationDirectory](-installation-directory/index) | [jvm]<br>data object [InstallationDirectory](-installation-directory/index.md) : [CefException](index.md) |
| [InstallationLock](-installation-lock/index) | [jvm]<br>data object [InstallationLock](-installation-lock/index.md) : [CefException](index.md) |
| [NotInitialized](-not-initialized/index) | [jvm]<br>data object [NotInitialized](-not-initialized/index.md) : [CefException](index.md) |
| [Startup](-startup/index) | [jvm]<br>data object [Startup](-startup/index.md) : [CefException](index.md) |
| [UnsupportedPlatform](-unsupported-platform/index) | [jvm]<br>data class [UnsupportedPlatform](-unsupported-platform/index.md)(val os: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, val arch: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?) : [CefException](index.md) |
| [UnsupportedPlatformPackage](-unsupported-platform-package/index) | [jvm]<br>data class [UnsupportedPlatformPackage](-unsupported-platform-package/index.md)(val os: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?, val arch: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?) : [CefException](index.md) |

## Properties

| Name | Summary |
|---|---|
| [cause](-error/index#-654012527%2FProperties%2F-889942040) | [jvm]<br>open val [cause](-error/index.md#-654012527%2FProperties%2F-889942040): [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? |
| [message](message) | [jvm]<br>open override val [message](message.md): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

## Functions

| Name | Summary |
|---|---|
| [addSuppressed](-error/index#282858770%2FFunctions%2F-889942040) | [jvm]<br>fun [addSuppressed](-error/index.md#282858770%2FFunctions%2F-889942040)(p0: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) |
| [fillInStackTrace](-error/index#-1102069925%2FFunctions%2F-889942040) | [jvm]<br>open fun [fillInStackTrace](-error/index.md#-1102069925%2FFunctions%2F-889942040)(): [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html) |
| [getLocalizedMessage](-error/index#1043865560%2FFunctions%2F-889942040) | [jvm]<br>open fun [getLocalizedMessage](-error/index.md#1043865560%2FFunctions%2F-889942040)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [getStackTrace](-error/index#2050903719%2FFunctions%2F-889942040) | [jvm]<br>open fun [getStackTrace](-error/index.md#2050903719%2FFunctions%2F-889942040)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[StackTraceElement](https://docs.oracle.com/javase/8/docs/api/java/lang/StackTraceElement.html)&gt; |
| [getSuppressed](-error/index#672492560%2FFunctions%2F-889942040) | [jvm]<br>fun [getSuppressed](-error/index.md#672492560%2FFunctions%2F-889942040)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)&gt; |
| [initCause](-error/index#-418225042%2FFunctions%2F-889942040) | [jvm]<br>open fun [initCause](-error/index.md#-418225042%2FFunctions%2F-889942040)(p0: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)): [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html) |
| [printStackTrace](-error/index#-1769529168%2FFunctions%2F-889942040) | [jvm]<br>open fun [printStackTrace](-error/index.md#-1769529168%2FFunctions%2F-889942040)()<br>open fun [printStackTrace](-error/index.md#1841853697%2FFunctions%2F-889942040)(p0: [PrintStream](https://docs.oracle.com/javase/8/docs/api/java/io/PrintStream.html))<br>open fun [printStackTrace](-error/index.md#1175535278%2FFunctions%2F-889942040)(p0: [PrintWriter](https://docs.oracle.com/javase/8/docs/api/java/io/PrintWriter.html)) |
| [setStackTrace](-error/index#2135801318%2FFunctions%2F-889942040) | [jvm]<br>open fun [setStackTrace](-error/index.md#2135801318%2FFunctions%2F-889942040)(p0: [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[StackTraceElement](https://docs.oracle.com/javase/8/docs/api/java/lang/StackTraceElement.html)&gt;) |
