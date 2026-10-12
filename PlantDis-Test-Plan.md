#This plan covers the PlantDis Flutter application in `ui_dev/flutter_test_application_1`. It combines the tests already implemented in the repository with manual and future validation needed for the features added during 2026.

The plan reflects the repository state at commit `e9cc99e` (6 October 2026). See also [CI/CD](https://github.com/spsaswat/plantdis/wiki/PlantDis-CI-CD) and [README](https://github.com/spsaswat/plantdis/blob/main/README.md).

## 1. Purpose

The test strategy is intended to provide evidence that PlantDis:

- starts and remains usable on its supported mobile and desktop targets;
- accepts single-leaf and drone-image inputs through the intended flows;
- preserves correct mask, crop, batch, model, and result data;
- behaves safely when models, network services, authentication, or inputs fail;
- does not regress the local guest and optional cloud modes added in 2026; and
- clearly separates software correctness from model-quality claims.

## 2. Scope

### In scope

- Flutter UI, navigation, input validation, and responsive layouts;
- local guest and authenticated/cloud data paths;
- single-image disease-analysis workflow;
- drone detection, manual labelling, SAM mask import, mask editing, batch processing, and result summaries;
- AI suggestion request, fallback, and topic-guard behaviour;
- serialization, storage paths, progress, cancellation, and error handling;
- Android, iOS, Windows, macOS, and Linux build compatibility;
- current automated unit/widget tests and available integration/performance tests; and
- reproducibility requirements for disease-model validation.

### Out of scope for the current automated suite

- clinical, agronomic, or regulatory certification;
- a claim that notebook metrics validate the exact `.tflite` files bundled in the app;
- live Firebase, Gemini, OpenRouter, and Google authentication testing in pull-request CI;
- real camera/gallery permission testing on every device;
- signed store releases and installation testing; and
- exhaustive hardware/GPU and accessibility-device coverage.

## 3. Test environments

| Environment | Current CI coverage | Additional test expectation |
|---|---|---|
| Android | Flutter tests/analyzer on Ubuntu; debug APK build | Install and smoke-test on at least one supported physical device or emulator before release |
| iOS | Unsigned debug build on macOS | Run smoke and permission tests on an iOS simulator/device before release |
| Windows | Debug desktop build | Run local/cloud mode, file-picker, native model, and batch-flow smoke tests on Windows |
| macOS | Debug desktop build | Run local guest, app-bundle asset, file-picker, and model-loading smoke tests on macOS |
| Linux | Debug desktop build | Run local guest, native dependencies, model loading, and batch-flow smoke tests on a representative distribution |

Use Flutter `3.41.7` and dependencies from `pubspec.lock` when reproducing CI. Record the operating-system version, device, Flutter version, source commit, app version, model filename/checksum, and configuration mode with release evidence.

## 4. Test levels and execution

### 4.1 Static analysis

Implemented in CI:

```bash
cd ui_dev/flutter_test_application_1
flutter pub get
flutter analyze --no-fatal-infos
```

### 4.2 Unit and widget tests

Implemented in CI:

```bash
flutter test --no-pub
```

At the documented revision, `test/` contains 53 `*_test.dart` files: 24 under `test/unit`, 21 under `test/ui`, seven under `test/widget`, and one top-level widget smoke test. The source contains 266 `test(...)` and 112 `testWidgets(...)` declarations. Parameterised loops can produce more runtime cases than this static declaration count.

The global `test/flutter_test_config.dart`:

- initializes the Flutter widget-test binding;
- resets mocked `SharedPreferences` for isolation; and
- loads Flutter's SDK Roboto font so layout tests do not depend on a machine-specific font path or Ahem's square glyph metrics.

### 4.3 Integration tests

Two device-oriented files exist but are **not run by the current GitHub Actions workflow**:

- `integration_test/app_test.dart`: boot/smoke flow with optional navigation, input, back navigation, and screenshots;
- `integration_test/performance_test.dart`: startup timing, first-screen screenshot, and an optional interaction performance trace.

Run on a selected device:

```bash
flutter test integration_test/app_test.dart -d <device-id>
flutter test integration_test/performance_test.dart -d <device-id>
```

These tests currently provide smoke evidence, not complete end-to-end disease-analysis coverage. The startup test reports a measurement but does not enforce a pass/fail performance threshold.

### 4.4 Manual functional tests

Manual testing remains necessary for platform file pickers, EXIF metadata, camera/gallery permissions, native inference libraries, real cloud services, large drone images, and visual interaction quality.

### 4.5 Model validation

Software tests verify transformations and control flow. They do not establish disease-classification accuracy. Model validation requires a fixed, licensed dataset, frozen model files/checksums, deterministic preprocessing, expected labels, an evaluation script, environment details, and archived result files.

Historical notebooks report accuracy, precision, recall, and confusion matrices (including a reported 99.24% result), but the repository does not currently provide a versioned validation package that maps those outputs to the exact model files bundled in the current application.

## 5. Current automated coverage inventory

| Area | Implemented coverage | Representative test files |
|---|---|---|
| Core data models | Construction, mapping/JSON round trips, copy/update behaviour, null/edge values | `plant_model_test.dart`, `image_model_test.dart`, `detection_result_test.dart`, `analysis_progress_test.dart` |
| Drone batch models | Request validation, leaf masks, batch state and serialization | `batch_segmentation_request_test.dart`, `leaf_mask_test.dart`, `drone_batch_model_test.dart` |
| Mask processing | Paint/erase, interpolation, bounding boxes, holes, connected regions, lasso, growth, selection, solidification, overlays | `mask_ops_test.dart` |
| SAM `.npy` input | v1/v2 headers, supported ranks/dtypes, normalization, empty masks, files with hundreds of masks (702), invalid order/type/rank/truncation | `npy_mask_reader_test.dart`, `sam_mask_pipeline_test.dart` |
| Automatic leaf segmentation | Tile layout, tile-edge detection, mask pasting against torchvision reference cases, overlap ratio, merging duplicate and tile-cut detections | `maskrcnn_postprocess_test.dart` |
| Drone image/crop utilities | DJI filename detection, generic-image rejection, minimum crop, orientation/dimension errors, clamping, masked JPEG creation | `drone_image_detector_test.dart`, `analysis_utils_test.dart` |
| Inference/segmentation lifecycle | Ordered progress, failure state, singleton behaviour, idempotent disposal/reset | `inference_service_test.dart`, `detection_service_singleton_test.dart`, `segmentation_service_lifecycle_test.dart` |
| Storage/auth logic | Paths, extensions, content types, IDs, image/result validation, storage utility success/failure cases, deferred local guest writes | `plant_service_auth_guard_test.dart`, `storage_utils_test.dart`, `local_guest_deferred_writes_test.dart` |
| AI chat/services | Topic relevance, response state, mocked Gemini/OpenRouter parsing, errors and fallbacks | `chat_guard_test.dart`, `chat_service_test.dart`, `gemini_service_test.dart`, `openrouter_service_test.dart` |
| Authentication/welcome UI | Required-field validation, errors, password display, navigation actions, layout, cloud/local selection | `login_page_test.dart`, `register_page_test.dart`, `welcome_page_test.dart` |
| Manual/automatic mask UI | Route flow, canvas interactions, editing tools, masks, help/controls, invalid states, automatic segmentation progress and cancel | `manual_segmentation_flow_test.dart`, `mask_editor_page_test.dart`, `auto_segmentation_progress_page_test.dart` |
| Batch UI | Progress accounting, healthy/diseased/failed/pending colours, image frame sizing, overlays and hit testing, batch saved before completion is reported | `batch_progress_test.dart`, `analysis_progress_widget_test.dart`, `batch_processing_runner_test.dart` |
| Shared UI | App bars, drawers, navigation, cards, dialogs, settings, responsive centring and error messages | tests under `test/ui/views/widgets` and `test/widget` |
| App smoke | Root widget rendering and basic navigation assumptions | `test/widget_test.dart`, `integration_test/app_test.dart` |

## 6. 2026 feature traceability

Status meanings:

- **Automated**: directly exercised by a current test under `test/` and run in CI.
- **Partial**: supporting logic/UI is tested, but the complete real-service or native flow is not.
- **Build only**: CI confirms compilation, not runtime behaviour.
- **Manual required**: no sufficient automated end-to-end test currently exists.

| 2026 feature/change | Existing evidence | Status | Required additional verification |
|---|---|---|---|
| macOS/iOS launch fixes | Both targets compile in the platform matrix | Build only | Launch packaged app/simulator build and exercise first screen, assets, permissions, and model loading |
| Local guest mode on macOS, Windows, Linux | Guest-aware widgets, storage/path utilities, drawer logout, and related models are tested | Partial | Persist, close/reopen, delete/logout, and analyse images on each desktop OS |
| Local guest persistence/path and analysis reopen fixes | Storage/path logic and UI components are tested | Partial | Verify real application-support paths, unique outputs, restart persistence, and reopening a saved result |
| Migration from `tflite_flutter` to `flutter_litert` | Five platform builds check native compilation | Build only | Run real model inference on every released platform and compare deterministic fixture output |
| Gemma-first Google flow and AI fallback | Chat guard and mocked Gemini/OpenRouter service behaviours are tested | Partial | Verify authorized live requests, timeouts, quota/error messages, fallback order, and no-key behaviour |
| Detector/model-name and potato-label corrections | Constant/model mapping tests cover relevant values | Partial | Run known labelled inputs and inspect displayed label/model selection |
| ONNX restored as default segmentation model | Segmentation lifecycle and mask pipeline logic are tested | Partial | Confirm default dropdown state and successful ONNX inference on supported platforms |
| Cross-platform API configuration loading | Platform builds include expected assets/config preparation | Partial | Test bundle, executable-adjacent file, environment/define fallback precedence without exposing real keys |
| Welcome cloud toggle and Windows cloud mode | Welcome and authentication widgets are tested; Windows compiles | Partial | Exercise local/cloud selection and Firebase login/data paths on Windows |
| Responsive overflow and automatic segmentation fixes | Responsive layout/widget and segmentation-related tests exist | Partial | Test narrow/wide windows and representative automatic segmentation images visually |
| Drone image detection by EXIF/filename | DJI/generic filename cases are unit tested | Partial | Add EXIF-positive/negative fixtures and verify picker routing on desktop |
| Manual drone labelling | Flow, mask editor, mask operations, and crop logic are tested | Partial | Complete multi-leaf manual edit, save, batch process, cancel, retry, and reopen scenarios |
| Drone batch processing/result pages | Batch models, progress accounting, overlays, and crop utilities are tested | Partial | Exercise successful, mixed-failure, cancellation, persistence, per-leaf navigation, and large-image batches end to end |
| SAM mask import (first called automatic drone segmentation) | `.npy` parser and SAM pipeline are unit tested | Partial | Import real supported files through the picker and validate mask/image alignment and user-facing rejection messages |
| Manual masks painted in shared mask editor | Detailed mask operations and editor widget tests exist | Automated/partial | Perform pointer/mouse interaction and visual review on desktop at multiple zoom/window sizes |
| Mask-editor help guides | Mask-editor page tests cover current controls/UI | Partial | Confirm help content opens from manual and automatic modes and matches current controls |
| Removed 512-mask limit on SAM import | Parser test reads a 702-mask file | Automated | Import the client's 702-mask file through the picker and process it |
| Faster drone batch processing | Deferred guest writes and batch-runner ordering are unit tested | Partial | Time a representative large batch on each desktop platform and check that results persist after closing the app |
| Gemini models replaced with `gemini-flash-latest` | Mocked Gemini service tests use the new model names | Partial | Send a live request with a valid key and confirm the response |
| Automatic leaf segmentation (local Mask R-CNN) | Tiling, mask pasting and merging are unit tested; progress page and cancel are widget tested | Partial | Run the real model on representative drone images on Windows, macOS and Linux; check mask quality, cancel, no-leaves-found and missing-model messages |
| Leaf segmentation model bundled on desktop only | Five platforms compile; CI builds without the model file | Build only | Confirm that desktop release packages contain `leaf_mask_rcnn_v3.onnx` and mobile packages do not |
| Expanded CI test/build coverage | `flutter test`, analyzer, Android and four-platform matrix are defined | Automated/build | Add integration devices, coverage/report artifacts, release builds, and protected required checks |

## 7. Functional test cases

The following cases define minimum release checks. Record **Pass**, **Fail**, **Blocked**, or **Not applicable**, with environment and evidence.

### Authentication and operating mode

| ID | Scenario | Steps | Expected result | Automation |
|---|---|---|---|---|
| AUTH-01 | Start in local guest mode | Launch app; choose local/guest mode | App opens without Firebase authentication and exposes supported local features | Partial widget coverage; manual platform run |
| AUTH-02 | Guest persistence | Add/analyse an image; close and reopen app | Saved local record/result can be reopened from the intended local list | Manual required |
| AUTH-03 | Guest logout/reset | Use drawer logout/reset action | Guest state is cleared as designed and welcome screen appears without stale records in memory | Widget coverage plus manual persistence check |
| AUTH-04 | Valid cloud login | Select cloud mode; enter valid test credentials | Authenticated home opens and cloud-backed records load | Manual/service environment |
| AUTH-05 | Invalid/missing credentials | Submit empty and invalid credentials | Inline errors appear; authentication is not called for locally invalid input; no crash | Automated widgets; live invalid-login check optional |
| AUTH-06 | Cloud unavailable | Disconnect network or use a controlled failing backend | User receives a useful error and can recover or return to local mode | Manual required |

### Single-leaf analysis

| ID | Scenario | Steps | Expected result | Automation |
|---|---|---|---|---|
| LEAF-01 | Valid RGB image | Select a clear single-leaf image | Image is accepted, resized/preprocessed, analysed, and a result is displayed/saved | Manual end-to-end required |
| LEAF-02 | Small image | Select a valid but low-resolution image | Flow does not claim a minimum resolution; app either analyses it safely or reports a concrete processing error | Manual required |
| LEAF-03 | Invalid/non-image input | Attempt to select malformed or unsupported content | Input is rejected without corrupting stored state | Utility coverage; manual picker check |
| LEAF-04 | Model asset missing | Run controlled build without required model asset | App reports failure/fallback without hanging or crashing | Manual controlled build |
| LEAF-05 | Result reopen | Complete analysis; leave and reopen its record | Disease, confidence, image, and associated result data remain consistent | Model serialization coverage; manual flow |

The current gallery flow requests images at no more than `1024 x 1024` with quality `85`; classifiers resize input to `224 x 224`. The app does not enforce a minimum resolution for the ordinary single-leaf flow.

### Drone input and segmentation

| ID | Scenario | Steps | Expected result | Automation |
|---|---|---|---|---|
| DRONE-01 | DJI-style image detection | Choose an image with recognized filename/metadata | App routes to the drone workflow | Filename unit coverage; EXIF/picker manual check |
| DRONE-02 | Generic single-leaf image | Choose a non-drone image | App does not incorrectly force the drone flow | Filename unit coverage; manual check |
| DRONE-03 | Manual multi-leaf labels | Draw at least two leaf regions and edit them | Regions remain selectable/editable and retain correct coordinates | Mask/editor automated coverage; manual flow |
| DRONE-04 | Supported SAM file | Import a matching C-order bool/u8 `.npy` mask | Valid non-empty masks appear aligned over the source image | Parser/pipeline automated; picker visual check |
| DRONE-05 | Unsupported SAM encoding | Import Fortran-order, float, invalid-rank, or truncated data | Import is rejected with a clear error; existing work is preserved | Automated parser rejection; manual message check |
| DRONE-06 | Mask dimension mismatch | Import masks whose dimensions do not match the source image | Import is rejected and explains the mismatch | Pipeline automated; manual message check |
| DRONE-07 | Empty masks and large mask counts | Import a file with empty instances, and a file with hundreds of masks (for example the client's 702-mask file) | Empty masks are skipped and reported; every non-empty mask is imported, with no upper limit | Automated parser coverage; manual import of a large real file |
| DRONE-08 | Mask editing tools | Paint, erase, lasso/fill, keep region, and select overlapping masks | Overlay and bounding box update correctly; intended connected region remains | Detailed automated mask coverage; manual interaction check |
| DRONE-09 | Help guides | Open help in manual and automatic editing flows | Instructions match visible tools and can be dismissed without losing edits | Partial widget coverage; manual content review |
| DRONE-10 | Automatic leaf segmentation | Choose **Automatic segmentation** for a representative drone image | Progress rises to 100%; the mask editor opens with one mask per detected leaf, aligned with the image | Post-processing and progress page automated; manual run with the real model |
| DRONE-11 | Cancel automatic segmentation | Choose **Cancel** while leaves are being found | The run stops, the home screen returns, and nothing is uploaded or saved | Widget coverage; manual run |
| DRONE-12 | No leaves or missing model | Run automatic segmentation on an image without leaves, and on a build without `leaf_mask_rcnn_v3.onnx` | A clear message appears and suggests manual segmentation; no crash | Manual required |

Supported SAM input is NumPy v1/v2/v3, C-order, boolean or unsigned 8-bit data with shape `(N,1,H,W)`, `(N,H,W)`, or `(H,W)`. The mask dimensions must match the source image. There is no limit on the number of masks.

### Batch processing and results

| ID | Scenario | Steps | Expected result | Automation |
|---|---|---|---|---|
| BATCH-01 | All regions succeed | Process several valid regions | Progress reaches total; batch summary and per-leaf results agree | Model/progress utilities automated; manual end-to-end |
| BATCH-02 | Region too small | Include a crop below `16 x 16` source pixels | Region is marked failed without aborting unrelated valid leaves | Minimum-crop unit coverage; manual batch check |
| BATCH-03 | Mixed success/failure | Cause one leaf analysis to fail | Completed and failed counts are correct; successful results remain accessible | Progress widgets/utilities; manual service failure |
| BATCH-04 | Cancel in progress | Cancel after processing starts | No new leaves start after cancellation point; completed work and final state are coherent | Manual required |
| BATCH-05 | Batch persistence | Finish batch; close/reopen; open batch card | Parent batch and leaf results load; batch parents remain represented as intended | Model serialization coverage; manual local/cloud checks |
| BATCH-06 | Result navigation | Open each leaf from batch summary | Correct image/region, status, model output, and navigation state are shown | Overlay hit-test coverage; manual flow |
| BATCH-07 | Large image/batch | Process representative upper-range image and region count | UI remains responsive, progress updates, memory use is acceptable, and failures are recoverable | Performance/manual required |

### AI suggestions

| ID | Scenario | Steps | Expected result | Automation |
|---|---|---|---|---|
| AI-01 | Relevant plant question | Ask a clear plant-disease question | Request is accepted and relevant response state is displayed | Topic guard/service mocked tests; live manual check |
| AI-02 | Off-topic question | Ask an unrelated question | Guard returns the appropriate out-of-scope response | Automated |
| AI-03 | Primary provider failure | Force primary API error/timeout with fallback configured | Fallback behaviour matches the configured order and the UI does not hang | Mocked partial coverage; manual controlled failure |
| AI-04 | No key/config | Launch without valid AI credentials | Core analysis remains usable; AI feature reports configuration issue without exposing secrets | Manual required |
| AI-05 | Malformed/rate-limited response | Return malformed data, 429, or server error | Error is handled consistently and retry does not duplicate messages | Mocked partial coverage; service contract test recommended |

## 8. Non-functional testing

### Performance and capacity

- Record cold/warm startup on each release platform.
- Measure single-image inference latency and peak memory on representative low/medium hardware.
- Measure drone import, overlay editing, and batch duration for small, typical, and upper-range inputs.
- Verify cancellation response time and UI responsiveness during batch work.
- Establish explicit thresholds before converting measurements into release gates. The current integration performance test has no threshold.

### Reliability and recovery

- Interrupt network access during cloud save and AI requests.
- Close the app during local write/batch processing and inspect restart state.
- Retry failed leaves without duplicating completed results.
- Verify missing/corrupt model, image, mask, and configuration errors are actionable.

### Security and privacy

- Confirm real API keys and credentials are absent from source, logs, screenshots, artifacts, and test fixtures.
- Test authorization boundaries for cloud records with two non-production accounts.
- Verify guest data remains local and cloud mode is opt-in as presented.
- Check uploaded image metadata and retention against the project's agreed privacy policy.
- Treat AI output as advisory; verify the UI does not present generated suggestions as professional diagnosis.

### Accessibility and usability

- Navigate primary flows with keyboard on desktop and screen reader on at least one mobile and one desktop platform.
- Check focus order, control labels, contrast, text scaling, error announcements, and non-colour status cues.
- Test narrow and wide windows for clipping/overflow, including login, welcome, mask editor, progress, and result pages.
- Confirm touch targets and pointer interactions remain usable at zoom/text-scale changes.

### Compatibility

- Test clean install and upgrade from the previous release where practical.
- Verify file paths with spaces and non-ASCII characters.
- Verify portrait/landscape mobile layouts and common desktop window sizes.
- Run native model inference, not only compilation, on every platform distributed to users.

## 9. Model-quality validation plan

To make accuracy claims reproducible, create a versioned validation bundle containing:

1. the exact model file and SHA-256 checksum;
2. model/application version and evaluation date;
3. dataset name, licence, acquisition source, immutable version/checksum, and class distribution;
4. explicit train/validation/test split files with duplicate/leakage checks;
5. preprocessing and label-order specification matching application code;
6. a non-interactive evaluation command or script with pinned dependencies and random seeds;
7. overall and per-class accuracy, precision, recall, F1-score, confusion matrix, sample count, and uncertainty where appropriate;
8. failure examples and stated limitations; and
9. archived machine-readable outputs, such as `metrics.json`/`metrics.csv`, linked to the source and model commit.

Do not copy the example values from stakeholder correspondence into a validation record unless they are produced by the named model and dataset. Until the mapping is established, describe 99.24% as a historical notebook result rather than a verified current-application metric.

## 10. Entry and exit criteria

### Entry criteria

- testable build and source commit are identified;
- requirements/acceptance criteria and affected platforms are known;
- required models, non-secret configuration, fixtures, and test accounts are available;
- the test environment is recorded; and
- known unrelated failures are documented.

### Pull-request exit criteria

- required GitHub Actions jobs pass;
- new/changed logic has proportionate automated tests;
- affected manual cases are completed when automation cannot represent the dependency;
- no unresolved critical/high defect is introduced; and
- documentation reflects user-visible behaviour and known limitations.

### Release exit criteria

- pull-request criteria are satisfied on the release commit;
- signed packages are installed and smoke-tested on every released platform;
- local guest and, when released, cloud mode are exercised;
- one successful and one failure-path analysis is recorded;
- model filenames/checksums and validation status are documented;
- no open Severity 1 or Severity 2 defect remains without explicit release-owner acceptance; and
- release notes, rollback instructions, and test evidence are archived.

## 11. Defect severity

| Severity | Definition | Examples |
|---|---|---|
| Severity 1 - Critical | Data/security compromise, unrecoverable corruption, or core app unavailable on all supported targets | Credential exposure, destructive cross-user data access, app cannot launch anywhere |
| Severity 2 - High | Core workflow unavailable or produces materially wrong/untraceable results with no practical workaround | Wrong label mapping, masks applied to the wrong image, batch loses completed results |
| Severity 3 - Medium | Feature defect with a workaround or limited platform/scope | One provider fallback fails, layout prevents one secondary action at a specific size |
| Severity 4 - Low | Cosmetic/documentation issue with negligible functional impact | Spacing, copy, non-blocking visual inconsistency |

Every defect should record build/commit, platform/device, operating mode, inputs (without private data), reproduction steps, expected/actual result, logs/screenshots, and severity rationale.

## 12. Evidence and reporting

For each test session retain:

- commit SHA, app/model versions, and model checksum;
- platform, device, OS, Flutter version, and configuration mode;
- CI run link or local command/output;
- pass/fail/blocked totals and skipped-case rationale;
- screenshots/logs with secrets and personal data removed;
- defect links and retest result; and
- dataset/version and machine-readable metrics for model validation.

## 13. Known gaps and test backlog

Priority additions are:

1. deterministic end-to-end inference fixtures with a fixed model checksum and expected class/output tolerance;
2. CI execution of integration smoke tests on at least one emulator/simulator;
3. end-to-end local guest persistence and drone batch tests;
4. EXIF-positive/negative drone image fixtures;
5. controlled Firebase/cloud contract tests in an isolated test project;
6. coverage reports and an agreed threshold based on meaningful risk, not a vanity percentage;
7. explicit performance budgets and regression comparison;
8. accessibility automation plus manual assistive-technology evidence; and
9. a reproducible model-validation bundle tied to every released model.

These gaps do not invalidate the current unit/widget suite, but they limit the claims that can be made from a green CI run. A green run currently demonstrates tested Dart/Flutter behaviour, static-analysis acceptance, and debug compilation across supported targets; it does not by itself prove production deployment readiness or disease-model accuracy.
