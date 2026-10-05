## Sprint Review

### Sprint Goal Review

The Sprint Goal was achieved. Guest mode now runs locally without Firebase on macOS, Windows and Linux, and Firebase is initialised only when it is needed. The model problems found in testing were fixed: the TensorFlow Lite library now loads on Windows and the background detection model loads correctly, so the leaf probability is no longer stuck at 70%. After the Week 8 desktop demonstration, the client's requirements and bug reports were completed in the following week.

### Completed Work

- Implemented the local guest flow on macOS, Windows and Linux and removed the Firebase dependency in local guest mode (Issue #134, Issue #135).
- Replaced `tflite_flutter` with `flutter_litert` to fix the model loading failure on Windows (Issue #136).
- Fixed the macOS model loading problem during detection (Issue #137).
- Fixed the background detection model loading failure that made the leaf probability always 70% (Issue #141).
- Aligned the detector model names and the potato label order with the client's specification, after testing with the client's images (Issue #139).
- Added built-in disease suggestions as a fallback for the AI suggestions (Issue #138).
- Switched the AI suggestions to a Gemma-first flow and loaded the API keys from a bundled configuration file (Issue #140).
- Added the "Save data on cloud" switch to the welcome screen (Issue #142) and made Linux always use guest mode (Issue #143).
- Fixed the Android overflow error and the segmentation that did not start automatically in guest mode (Issue #144, Issue #145).
- Added cloud mode support for Windows.
- Fixed several CI failures caused by duplicate TensorFlow dependencies, the Flutter version and the API-key configuration.
- Demonstrated the desktop app to the client in Week 8.
- Continued data labelling.

### Incomplete or Continuing Work

- Data labelling continued into the next sprint.
- The drone-specific features had not been started; the client requested the first one, a drone-image option on desktop, at the end of the sprint.

### Stakeholder Feedback

In Week 7 the team reported that the model prediction always showed a confidence of 70%. The client suggested providing a downloadable trained model and making previously trained models accessible, and the team agreed to integrate the client's model and check that outputs were no longer constant and that mobile and desktop results were consistent. In Week 8 the client reviewed the desktop demonstration. It confirmed two bugs (a mobile app error and the desktop app not processing automatically), asked for a Local Mode switch, confirmed that Linux only needs local-only mode, and asked for a new GitHub milestone for the next stage, with the related issues linked to it.

### Sprint Outcome

The Sprint made the desktop app independent of Firebase for guest users and fixed the model loading problems that made results unreliable. Together with the "Save data on cloud" switch, the app now works in a cloud mode and a fully local mode on supported platforms, and the bugs the client reported were fixed in the following week.
