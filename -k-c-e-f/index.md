//[kcef](../../../index)/[dev.datlag.kcef](../index.md)/[KCEF](index.md)

# KCEF

[jvm]\
data object [KCEF](index)

## Types

| Name | Summary |
|---|---|
| [InitError](-init-error/index) | [jvm]<br>fun interface [InitError](-init-error/index.md) |
| [InitRestartRequired](-init-restart-required/index) | [jvm]<br>fun interface [InitRestartRequired](-init-restart-required/index.md) |
| [NewClientOrNull](-new-client-or-null/index) | [jvm]<br>fun interface [NewClientOrNull](-new-client-or-null/index.md) |

## Functions

| Name | Summary |
|---|---|
| [dispose](dispose) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>suspend fun [dispose](dispose.md)() |
| [disposeBlocking](dispose-blocking) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>fun [disposeBlocking](dispose-blocking.md)() |
| [init](init) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)<br>suspend fun [init](init.md)(builder: [KCEFBuilder](../-k-c-e-f-builder/index.md), onError: [KCEF.InitError](-init-error/index.md) = InitError {  }, onRestartRequired: [KCEF.InitRestartRequired](-init-restart-required/index.md) = InitRestartRequired {  })<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)<br>suspend fun [init](init.md)(builder: [KCEFBuilder](../-k-c-e-f-builder/index.md).() -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html), onError: [KCEF.InitError](-init-error/index.md) = InitError {  }, onRestartRequired: [KCEF.InitRestartRequired](-init-restart-required/index.md) = InitRestartRequired {  }) |
| [initBlocking](init-blocking) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)<br>fun [initBlocking](init-blocking.md)(builder: [KCEFBuilder](../-k-c-e-f-builder/index.md), onError: [KCEF.InitError](-init-error/index.md) = InitError {  }, onRestartRequired: [KCEF.InitRestartRequired](-init-restart-required/index.md) = InitRestartRequired {  })<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)<br>fun [initBlocking](init-blocking.md)(builder: [KCEFBuilder](../-k-c-e-f-builder/index.md).() -&gt; [Unit](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html), onError: [KCEF.InitError](-init-error/index.md) = InitError {  }, onRestartRequired: [KCEF.InitRestartRequired](-init-restart-required/index.md) = InitRestartRequired {  }) |
| [newClient](new-client) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>suspend fun [newClient](new-client.md)(): CefClient |
| [newClientBlocking](new-client-blocking) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>fun [newClientBlocking](new-client-blocking.md)(): CefClient |
| [newClientOrNull](new-client-or-null) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)<br>suspend fun [newClientOrNull](new-client-or-null.md)(onError: [KCEF.NewClientOrNull](-new-client-or-null/index.md) = NewClientOrNull {  }): CefClient? |
| [newClientOrNullBlocking](new-client-or-null-blocking) | [jvm]<br>@[JvmStatic](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-static/index.html)<br>@[JvmOverloads](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/index.html)<br>fun [newClientOrNullBlocking](new-client-or-null-blocking.md)(onError: [KCEF.NewClientOrNull](-new-client-or-null/index.md) = NewClientOrNull {  }): CefClient? |
