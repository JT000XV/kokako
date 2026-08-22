# kokako

Minecraft Java Edition 26.2 resource-pack workspace.

## Vanilla 26.2 baseline

Minecraft 26.2 uses resource-pack version **88.0**. This repository intentionally does **not** redistribute Mojang's copyrighted vanilla texture files.

Instead, use the included PowerShell extractor to copy the vanilla `assets/minecraft` tree from your own installed Minecraft 26.2 client JAR into a local `vanilla-26.2/` working directory.

### Windows quick start

1. Install/launch Minecraft Java Edition 26.2 once with the official launcher.
2. Clone this repository.
3. From the repository root, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\extract-vanilla-26.2.ps1
```

The script looks for:

```text
%APPDATA%\.minecraft\versions\26.2\26.2.jar
```

and extracts the vanilla resource-pack assets into:

```text
vanilla-26.2\assets\minecraft\
```

It also creates a 26.2-compatible `pack.mcmeta` in that generated folder.

If your Minecraft installation is elsewhere, provide the JAR explicitly:

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\extract-vanilla-26.2.ps1 -JarPath "D:\Minecraft\.minecraft\versions\26.2\26.2.jar"
```

## Working pack

`pack.mcmeta` at the repository root is a clean 26.2-compatible starting point. Put only textures/models/sounds/etc. that you actually modify under `assets/minecraft/` and Minecraft will fall back to vanilla for everything else.
