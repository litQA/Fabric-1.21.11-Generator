<img width="1000" alt="fabric generator banner 1 21 11" src="https://github.com/user-attachments/assets/b2ff8988-cd71-42c3-9b53-84d1e35ab98f" />

# Minecraft Fabric 1.21.11 Generator

A Fabric generator for Minecraft 1.21.11 and MCreator 2026.3. The project produces an installable
MCreator generator archive with Fabric Loader 0.20.1 and Fabric API 0.141.6 support.

## Requirements

- JDK 25 for building the plugin and for generated projects
- Gradle 9.9.2, or the bundled wrapper
- MCreator 2026.3.48716 or a later 2026.3 patch build

## Build

```powershell
.\gradlew.bat build packagePlugin --offline --no-daemon --console=plain
```

Output: `build/dist/generator-fabric-1.21.11.zip`.

## Install

1. Close MCreator.
2. Copy the archive to the MCreator `plugins` directory.
3. Start MCreator and select the Minecraft Fabric 1.21.11 generator for a new workspace.
4. Run **Generate code** once to copy the workspace base.

## Validation

```powershell
pwsh -NoProfile -File .\tools\validate.ps1
pwsh -NoProfile -File .\tools\check-archive.ps1
```

`validate.ps1` checks FreeMarker/YAML syntax, include resolution, template references and forbidden
API usage. `check-archive.ps1` reports the archive structure and SHA-256 digest.

## Layout

```
plugin-branch-2026.3/
  build.gradle                 resource build, checks and packaging
  gradle.properties            version and toolchain properties
  src/main/resources/          generator trees, plugin metadata and license resources
  tools/                       validation and archive inspection
  docs/                        documentation
  CHANGELOG.md                 release history
  LICENSE                      CC BY-NC 4.0
```

## Documentation

- `docs/01-BASELINE-INVENTORY.md` — technical baseline
- `docs/02-ADAPTATION.md` — adaptation notes
- `docs/03-DIFF-MATRIX.md` — difference matrix
- `docs/04-FEATURE-MAPPING.md` — feature coverage
- `docs/05-TEST-REPORT.md` — validation report
- `docs/06-KNOWN-LIMITATIONS.md` — limitations and roadmap
- `docs/07-RELEASE-VERIFICATION.md` — release verification checklist
- `docs/MIGRATION-REPORT.md` — EAP-to-release migration record

## License

CC BY-NC 4.0. See `LICENSE` and `NOTICE.md` for attribution.

# MCreator - Minecraft Mod Maker

[![MCreator](https://mcreator.net/image/brand/mcreator300s.png)](https://mcreator.net/)

MCreator is an open-source software used to make Minecraft Java Edition mods, Minecraft Bedrock Edition Add-Ons, resource packs, and data packs using an intuitive easy-to-learn interface or with an integrated code editor. It is used worldwide by Minecraft players, aspiring mod developers, for education, online classes, and STEM workshops. 

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
