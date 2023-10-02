//[kcef](../../../../index)/[dev.datlag.kcef](../../index.md)/[KCEFBuilder](../index.md)/[Settings](index.md)/[packLoadingDisabled](pack-loading-disabled.md)

# packLoadingDisabled

[jvm]\
var [packLoadingDisabled](pack-loading-disabled): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

Set to true to disable loading of pack files for resources and locales. A resource bundle handler must be provided for the browser and render processes via CefApp::GetResourceBundleHandler() if loading of pack files is disabled. Also configurable using the &quot;disable-pack-loading&quot; command- line switch.
