//[kcef](../../../../index)/[dev.datlag.kcef](../../index.md)/[KCEFBuilder](../index.md)/[Settings](index.md)/[cachePath](cache-path.md)

# cachePath

[jvm]\
var [cachePath](cache-path): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)?

The location where cache data will be stored on disk. If empty an in-memory cache will be used for some features and a temporary disk cache for others. HTML5 databases such as localStorage will only persist across sessions if a cache path is specified.
