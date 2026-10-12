This page describes the automation currently implemented for the PlantDis Flutter application. It reflects the repository state at commit `e9cc99e` (6 October 2026).

> **Current status:** PlantDis has continuous integration (CI) for tests, static analysis, and debug builds on five target platforms. It does **not** currently have an automated deployment or release pipeline. Distribution remains a manual process.

See also: [Test Plan](https://github.com/spsaswat/plantdis/wiki/PlantDis-Test-Plan) and the repository [README](https://github.com/spsaswat/plantdis/blob/main/README.md).

## Scope

The workflow validates the Flutter project in `ui_dev/flutter_test_application_1`. Changes outside that directory do not trigger it unless the workflow file itself changes.

The workflow is defined in:

```text
.github/workflows/flutter_ci.yml
```

## Triggers

`PlantDis Flutter CI` runs on:

- a push to `main` that changes the Flutter project or the workflow file;
- a pull request targeting `main` that changes the Flutter project or the workflow file; or
- a manual `workflow_dispatch` request from GitHub Actions.

Documentation-only changes outside the Flutter project, including these Wiki source pages, do not trigger the workflow under the current path filters.

## Toolchain

| Component | Current configuration |
|---|---|
| Flutter | `3.41.7` |
| Source checkout | `actions/checkout@v5` |
| Flutter setup | `subosito/flutter-action@v2` with SDK caching enabled |
| Primary runner | `ubuntu-latest` |
| Platform runners | `macos-latest`, `windows-latest`, `ubuntu-latest` |
| Build mode | Debug |

The Flutter version is pinned so local and CI results can be compared against a known SDK. Package versions are resolved from `pubspec.lock`.

## Pipeline structure

```text
Push / pull request / manual run
  |
  +-- build (Ubuntu)
  |     1. Check out source
  |     2. Install Flutter 3.41.7 and restore SDK cache
  |     3. flutter pub get
  |     4. flutter test --no-pub
  |     5. flutter analyze --no-fatal-infos
  |     6. flutter build apk --debug
  |
  +-- build-platforms (matrix, fail-fast disabled)
        +-- iOS:     flutter build ios --debug --no-codesign
        +-- Windows: flutter build windows --debug
        +-- macOS:   flutter build macos --debug
        +-- Linux:   flutter build linux --debug
```

The two jobs run independently. `fail-fast: false` allows every platform result to be collected even when one matrix target fails.

## Primary validation job

The `build` job runs on Ubuntu and is the only current job that executes the automated Flutter test suite.

### Dependency installation

```bash
flutter pub get
```

### Automated tests

```bash
flutter test --no-pub
```

This discovers tests under `test/`. It does not run the device-based files under `integration_test/`. See the [Test Plan](https://github.com/spsaswat/plantdis/wiki/PlantDis-Test-Plan) for the test inventory and the separate integration-test commands.

### Static analysis

```bash
flutter analyze --no-fatal-infos
```

Errors and warnings still fail the command. Informational diagnostics are reported but are not fatal because `--no-fatal-infos` is used.

### Android build check

```bash
flutter build apk --debug
```

This confirms that the Android application and its Flutter dependencies compile. The APK is not currently uploaded as a workflow artifact or published as a release.

## Cross-platform build matrix

| Platform | Runner | Preparation | Build command | What the check proves |
|---|---|---|---|---|
| iOS | `macos-latest` | Code signing disabled | `flutter build ios --debug --no-codesign` | The iOS target compiles without requiring a signing certificate |
| Windows | `windows-latest` | Windows desktop enabled; `api_config.json` copied beside the project build input | `flutter build windows --debug` | The Windows runner, plugins, native libraries, and CMake configuration compile |
| macOS | `macos-latest` | macOS desktop enabled; Xcode signing disabled | `flutter build macos --debug` | The macOS target and native dependencies compile |
| Linux | `ubuntu-latest` | Linux desktop enabled; native GTK/CMake packages installed; `api_config.json` copied | `flutter build linux --debug` | The Linux target and native dependencies compile |

The Linux job installs `clang`, `cmake`, `ninja-build`, `pkg-config`, `libgtk-3-dev`, and `libstdc++-12-dev` before building.

The Windows CMake project also sets a compatibility policy floor for Firebase's older native CMake declarations when the runner uses CMake 4 or later. This was added to keep the Windows build viable on current hosted runners.

## Model files

CI checks out the repository only, so the large model files kept out of Git (listed in the README) are absent. `assets/models/desktop/` is kept in Git with a `.gitkeep` file so that its asset declaration in `pubspec.yaml` still resolves (commit `e9cc99e`). The builds therefore compile without the segmentation and background models, and CI does not check that those models load.

## Configuration and secrets

The workflow copies the repository's template/configuration asset:

```bash
cp assets/secrets/api_config.json api_config.json
```

for Windows and Linux build preparation. This is a build-time compatibility step, not an injection of production credentials.

Rules for CI configuration:

- never commit real API keys, service-account credentials, signing keys, or private certificates;
- use GitHub Actions secrets or environment protection if a future job requires credentials;
- do not print secret values to workflow logs;
- retain placeholder values in tracked configuration files; and
- require reviewer approval for any future production deployment environment.

The current debug-build workflow does not require production deployment secrets.

## Local reproduction

From the Flutter project directory:

```bash
cd ui_dev/flutter_test_application_1
flutter --version
flutter pub get
flutter test --no-pub
flutter analyze --no-fatal-infos
flutter build apk --debug
```

Use Flutter `3.41.7` when reproducing CI failures. To reproduce a desktop check, run the corresponding command on its supported host operating system. An iOS build requires macOS and Xcode; a Windows build requires Windows and Visual Studio desktop build tools.

## Expected pull-request checks

A pull request that changes the Flutter application should not be merged until:

1. the Ubuntu `build` job passes;
2. all four `build-platforms` matrix entries pass;
3. failures are reproduced or explained rather than bypassed; and
4. any feature-specific manual checks in the [Test Plan](https://github.com/spsaswat/plantdis/wiki/PlantDis-Test-Plan) are recorded when the change affects device services, cloud services, model output, or platform UI.

Repository administrators should configure these jobs as required branch-protection checks for `main`. Branch protection is a GitHub repository setting and is not defined by the workflow file itself.

## Failure triage

| Failure stage | First checks |
|---|---|
| `flutter pub get` | Verify `pubspec.yaml`/`pubspec.lock`, SDK constraints, and package availability |
| `flutter test` | Run the failing test file locally; check mocks, global test configuration, fonts, timers, and platform-channel stubs |
| `flutter analyze` | Fix analyzer errors/warnings; informational diagnostics alone should not fail this command |
| Android build | Check Gradle/JDK compatibility, Android manifest/resources, and native plugin versions |
| iOS/macOS build | Check Xcode/Pod dependencies, entitlements, minimum deployment target, and signing-related settings |
| Windows build | Check Visual Studio components, CMake policy compatibility, native DLLs, and generated plugins |
| Linux build | Check installed GTK/CMake packages, plugin native dependencies, and bundled configuration paths |

When a hosted runner update causes a platform failure, prefer pinning or explicitly supporting the changed toolchain over disabling the platform check.

## CI changes made in 2026

| Date | Change |
|---|---|
| March-April | CI fixes accompanied the Flutter/platform migration and dependency changes |
| 21 September | Added iOS, Windows, macOS, and Linux debug-build checks |
| 21 September | Added a CMake 4 compatibility floor for Firebase on Windows |
| 21 September | Upgraded checkout actions to `actions/checkout@v5` for the Node.js 24 transition |
| 22 September | Added `flutter test --no-pub` to the Ubuntu job and repaired tests/helpers so the suite can run in CI |

## Current limitations and recommended next steps

The following are not implemented in the current workflow:

- device/emulator execution of `integration_test/`;
- coverage generation or a minimum coverage threshold;
- release-mode builds;
- signed Android, iOS, macOS, Windows, or Linux packages;
- artifact retention;
- automated model-quality evaluation against a versioned dataset;
- dependency or secret scanning; and
- automatic deployment to an app store, package registry, website, or GitHub Release.

A safe next increment would be to upload unsigned debug build artifacts and test reports for pull requests. Automated deployment should be introduced only after release signing, versioning, protected environments, rollback, and ownership are agreed.

## CD and release status

There is currently no continuous deployment stage. A successful CI run means the code passed the configured test, analysis, and compilation checks; it does not mean that a release was signed, installed, smoke-tested, or delivered to users.

Until a release workflow is added, maintainers should use a documented manual release checklist that records:

- the source commit and application version;
- successful required CI checks;
- platform-specific package and signing steps;
- smoke-test evidence on each released platform;
- model filenames and checksums included in the package;
- configuration used without exposing secrets; and
- release notes and rollback instructions.
