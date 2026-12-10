# You Tube

A branded build configuration for [Su-Tube](https://github.com/Suhareb/Su-Tube), pinned to upstream release **v1.22**.

## Branding
- App display name: **You Tube**
- Launcher icon: custom dark-and-red play-button design in `branding/`
- Upstream source is retained as the `Su-Tube` Git submodule.

## Build
Open **Actions → Build You Tube APK → Run workflow**. The workflow checks out the pinned upstream source, applies the app name and launcher icon, and builds a debug APK.

Or clone with submodules:
```bash
git clone --recurse-submodules https://github.com/nitinch8789-cmd/YouTube-.git
```

The upstream project remains licensed and maintained by its original authors. Review its LICENSE and release notes before redistribution.
