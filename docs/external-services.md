# Catch the Smeagol: external dependency inventory

## Source and applicability

Small Kotlin/Android demonstration-style project based on bounded source size and simple Gradle setup. No verified live store listing. Not marked abandoned simply because the snapshot is old.

- `CatchTheSmeagol`, branch `master`, commit `ab506101c28a4f12dbe521f8a2c140364503becc` (2018-04-28 snapshot). Scoped files read: 6.

## Runtime integrations

| Service | Observed role and confidence | Source evidence |
|---|---|---|
| No observed external runtime service | Current scoped source/config scan contains no third-party runtime network SDK or endpoint. This is not a guarantee about other refs, plugins, hidden build settings or deployed builds. | `app/build.gradle`, `AndroidManifest.xml`, all scoped first-party Kotlin files |

## Build and distribution

Legacy Android Gradle/Kotlin and Google Maven/JCenter-era build dependency resolution. No observed native CI workflow, store upload integration, signing account or provider billing. No build was attempted.

## Ownership and current state

An SDK declaration proves dependency, and a first-party call site proves source integration, not live availability, authorization, paid usage or a current rollout. Provider console identity and account/billing state were not inspected. No secrets, URL parameters, private identity or signed artifacts are reproduced here.
