//[kcef](../../../../index)/[dev.datlag.kcef](../../index.md)/[InitProgress](../index.md)/[Builder](index.md)

# Builder

[jvm]\
class [Builder](index)

## Constructors

| | |
|---|---|
| [Builder](-builder) | [jvm]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [NoProgressCallback](-no-progress-callback/index) | [jvm]<br>fun interface [NoProgressCallback](-no-progress-callback/index.md) |
| [ProgressCallback](-progress-callback/index) | [jvm]<br>fun interface [ProgressCallback](-progress-callback/index.md) |

## Functions

| Name | Summary |
|---|---|
| [build](build) | [jvm]<br>fun [build](build.md)(): [InitProgress](../index.md) |
| [onDownloading](on-downloading) | [jvm]<br>fun [onDownloading](on-downloading.md)(callback: [InitProgress.Builder.ProgressCallback](-progress-callback/index.md)): [InitProgress.Builder](index.md) |
| [onExtracting](on-extracting) | [jvm]<br>fun [onExtracting](on-extracting.md)(callback: [InitProgress.Builder.NoProgressCallback](-no-progress-callback/index.md)): [InitProgress.Builder](index.md) |
| [onInitialized](on-initialized) | [jvm]<br>fun [onInitialized](on-initialized.md)(callback: [InitProgress.Builder.NoProgressCallback](-no-progress-callback/index.md)): [InitProgress.Builder](index.md) |
| [onInitializing](on-initializing) | [jvm]<br>fun [onInitializing](on-initializing.md)(callback: [InitProgress.Builder.NoProgressCallback](-no-progress-callback/index.md)): [InitProgress.Builder](index.md) |
| [onInstall](on-install) | [jvm]<br>fun [onInstall](on-install.md)(callback: [InitProgress.Builder.NoProgressCallback](-no-progress-callback/index.md)): [InitProgress.Builder](index.md) |
| [onLocating](on-locating) | [jvm]<br>fun [onLocating](on-locating.md)(callback: [InitProgress.Builder.NoProgressCallback](-no-progress-callback/index.md)): [InitProgress.Builder](index.md) |
