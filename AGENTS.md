# Terminology

The Kotlin/JVM library `io.h4h:terminology` supplies codes and device mappings for FHIR R4.
`CodeableEnumeration` in `fhir-base-kotlin` builds `coding` and `codeableConcept` from each
enum's `system`, `code` and `display`.

## Changing a coding

- Check the exact system and code together. In `ECGConclusions`, new entries default
  to SNOMED unless explicitly assigned to `Systems.H4H`.
- Apple Watch classifications and custom H4H ECG conclusions use the enum name as
  the code, so a rename changes the value consumers receive.
- Keep unit codes separate from display text. For example, `Units.mmHg.quantity(120.0)`
  sets `code` to `mm[Hg]` and `unit` to `mmHg`.

## Mapping ECG classifications

Keep device classifications in [codesets](lib/src/main/kotlin/io/h4h/terminology/codesets)
and map them to `ECGConclusions` in [ECGConclusions+Mappings.kt](lib/src/main/kotlin/io/h4h/terminology/mappings/ECGConclusions+Mappings.kt).
Preserve the full list returned by `toECGConclusion()`. Kardia's `sinus_rhythm_multiple_pacs`
has the code `sinus_rhythm,multiple_pacs` and maps to both `SinusRhythm` and
`PrematureAtrialComplexes`, in that order.

## Verification

Run `./gradlew :lib:test` from the repository root (`.\gradlew.bat :lib:test` in PowerShell).
If dependency resolution needs GitHub Packages credentials, [lib/build.gradle.kts](lib/build.gradle.kts)
reads `gpr.user` and `gpr.key` or the `USERNAME` and `TOKEN` environment variables.

`LibraryTest` only prints examples. For a changed coding, assert the expected system
and code as literals. For a mapping, assert the entire result list.
