# Migration Report

## 1. Summary

This report records the upgrade of the Fabric 1.21.11 generator from the MCreator 2026.3 EAP plugin
API to the MCreator 2026.3 release. The generator sources moved from `plugin/` to
`plugin-branch-2026.3/`, and the plugin and generated-project toolchains were aligned with the
project data standard.

The 2026.3 EAP-to-release change required no template API rewrite. The compatibility floor, plugin
identity, Java target, Loom version, Gradle wrapper and documentation were updated instead.

## 2. Deliverables

| Item | Value |
|---|---|
| Plugin archive | `build/dist/generator-fabric-1.21.11.zip` |
| Version | 2026.3-1.0.13.30-beta |
| MCreator API | `[202600348716, 202600399999]` |
| License | CC BY-NC 4.0 |
| Documentation | `docs/` |
| Changelog | `CHANGELOG.md` |

## 3. Scope

- plugin metadata and MCreator compatibility range;
- Java, Loom and Gradle versions for the plugin and generated projects;
- workspace build files, module metadata and Mixin compatibility level;
- Gradle wrappers for the plugin, entry workspace and both embedded base layers;
- validation tools, build checks and release scripts;
- documentation, changelog and this migration report.

## 4. Compatibility matrix

| Component | Version |
|---|---|
| MCreator | 2026.3.48716 |
| Minecraft | 1.21.11 |
| Java (generated mods) | 25 |
| Java (plugin build) | 25 |
| Fabric Loader | 0.20.1 |
| Fabric API | 0.141.6 |
| Fabric Loom | 1.19 |
| Gradle | 9.9.2 |
| Data-pack format | 94.1 |
| Mappings | Mojang official, named namespace |

## 5. Key changes

- The supported MCreator API range now starts at release build `202600348716`; the EAP build
  `202600344621` is no longer accepted.
- Plugin name, description, author and credits now match the data standard.
- Generated projects target Java 25, use Fabric Loom 1.19 and require the Mixin `JAVA_25`
  compatibility level.
- All plugin and workspace wrappers use Gradle 9.9.2 and the public distribution URL.
- Build and static validation now enforce the release API floor and the Java 25/Gradle 9.9.2/Loom
  1.19 toolchain.
- Documentation uses the `plugin-branch-2026.3` layout and the new changelog format.

## 6. Verification

- Static validation: 1677 templates, 171 YAML documents, 836 includes, 645 template references and
  1887 resources validated successfully.
- Plugin build: `build packagePlugin` completed successfully on JDK 25 with Gradle 9.9.2.
- Distribution: 2000 entries, valid structure, 1,243,353 bytes and SHA-256
  `B332AE4F0EF4DB1000ACC144E612D58D12EFDC3A9E33BE1B21AF5B73A1B377BD`.
- Runtime acceptance remains pending; no MCreator 2026.3 release application was available in the
  workspace for an in-app test. The checklist in `07-RELEASE-VERIFICATION.md` covers that step.

Detailed results are in `05-TEST-REPORT.md`.

## 7. Known Limitations

- Entity NBT values are session-local.
- Fluid tinting is static.
- Per-craft damage remainders are unavailable in 1.21.11.
- Configuration elements require Forge Config API Port at runtime.
- Some 2026.3 features remain on the roadmap.
- Plugin builds and generated projects require JDK 25.

See `06-KNOWN-LIMITATIONS.md` for the full risk register and mitigations.

## 8. Installation

1. Close MCreator 2026.3.
2. Copy `build/dist/generator-fabric-1.21.11.zip` to the MCreator `plugins` directory.
3. Start MCreator, create a Fabric 1.21.11 workspace and run **Generate code**.
4. Build the generated project with its Gradle wrapper on JDK 25.
