# Validation Report

## 1. Scope

Validation covers the generator resources, template parsing, template references, archive structure
and packaging for Minecraft 1.21.11 with Fabric Loader 0.20.1, Fabric API 0.141.6 and MCreator 2026.3
release (build 48716).

## 2. Environment

| Item | Value |
|---|---|
| Operating system | Windows 11 |
| Plugin build JDK | 25 |
| Generated-mod JDK target | 25 |
| Gradle | 9.9.2 |
| Fabric Loom | 1.19 (remap) |
| Minecraft | 1.21.11 |
| Mappings | Mojang official, named namespace |
| MCreator API | `[202600348716, 202600399999]` |
| Plugin archive | `build/dist/generator-fabric-1.21.11.zip` |

## 3. Static validation

The `PluginValidator` tool parses every generator resource and checks:

- FreeMarker syntax for all templates;
- YAML syntax for all definition and mapping documents;
- `#include` and `@addTemplate` resolution;
- definition-to-template references;
- forbidden 26.x-only API usage;
- plugin metadata, build invariants, access-widener namespace, wrapper configuration, Java 25 and
  license.

Result:

```
templates parsed : 1677
yaml documents   : 171
includes checked : 836
template refs    : 645
resources        : 1887
RESULT: OK
```

The archive checker reports 2000 entries, a valid structure and the SHA-256 digest of the packaged
plugin.

## 4. API verification

API signatures were verified against the mapped Minecraft 1.21.11 jar and the Fabric API 0.141.6
modules with `javap` during the 1.21.11 baseline work. The verification covered, among others:

- `BlockBehaviour` light and interaction hooks;
- `AbstractWidget`/`AbstractButton`/`AbstractSliderButton` render methods;
- `Item.Properties#component`, `BlocksAttacks`, `DataComponents`;
- `SavedDataType`, `ItemInput`, `Recipe#assemble`;
- `PayloadTypeRegistry`, `KeyBindingHelper`, `EntityModelLayerRegistry`, `ParticleFactoryRegistry`,
  `ItemGroupEvents`, `FuelRegistryEvents`, `ServerWorldEvents`,
  `ServerEntityWorldChangeEvents`, `PlayerLookup`, `FluidRenderHandlerRegistry`;
- `PortalShape`/`PortalForcer`, `PointOfInterestHelper`, the six-argument
  `VillagerProfession` constructor, `WoodTypeBuilder`/`addSupportedBlock`, and the 1.21.11
  `TreeConfiguration` schema (`force_dirt` plus `dirt_provider`).

The MCreator 2026.3 EAP-to-release change did not require template API edits. This release changes
the API compatibility floor, Java target, Loom version and Gradle wrapper.

## 5. Acceptance builds

No new generated-project acceptance build or runtime session was run for
`2026.3-1.0.13.30-beta`. The available automation verified resources, metadata and packaging only.
The previous four-workspace acceptance results belong to `2026.3-1.0.12.3-beta` and its Java 21,
Loom 1.14, Gradle 9.8.0 toolchain; they are historical evidence, not sign-off for this release.

Release sign-off requires a clean MCreator 2026.3 installation, one generated workspace build and the
runtime checks in `07-RELEASE-VERIFICATION.md`.

## 6. Runtime checks

Runtime checks are pending user verification on the release toolchain. The checks below must be
completed before the release is marked stable:

- world creation and chunk generation complete without registry errors;
- player variables and world/map variables persist correctly;
- block entities are registered before placement and do not raise null-type exceptions;
- transparent blocks, plants and fluids use the correct render layer;
- armour equipment layers and inventory models render correctly;
- custom item and block models resolve their textures.

## 7. Distribution

| Item | Value |
|---|---|
| Archive | `build/dist/generator-fabric-1.21.11.zip` |
| Size | 1,243,353 bytes |
| Entries | 2000 |
| SHA-256 | `B332AE4F0EF4DB1000ACC144E612D58D12EFDC3A9E33BE1B21AF5B73A1B377BD` |
| License | CC BY-NC 4.0 |

All wrapper files in the plugin and the three workspace templates use the official public Gradle
9.9.2 distribution URL. The packaged archive contains no local drive path, `file:///` URL or
`Reference resources` reference in its text resources.

## 8. Validation commands

From `plugin-branch-2026.3`:

```powershell
.\gradlew.bat build packagePlugin --offline --no-daemon --console=plain
pwsh -NoProfile -File .\tools\validate.ps1
pwsh -NoProfile -File .\tools\check-archive.ps1
```

## 9. Known constraints

Known limitations and roadmap items are listed in `06-KNOWN-LIMITATIONS.md`. They remain relevant to
the pending release verification.
