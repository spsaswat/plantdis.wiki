## Sprint Product Backlog Items (PBIs)

| Priority | PBI | Description | Owner | Estimate | Status |
| ---: | --- | --- | --- | --- | --- |
| 1 | [Issue #134: MacOS guest flow local storage](https://github.com/spsaswat/plantdis/issues/134) | Remove the reliance on Firebase in the macOS "Continue as guest" flow and implement it locally. | Yubin Zhan | Medium | Completed |
| 2 | [Issue #135: Remove Firebase dependency in local guest mode](https://github.com/spsaswat/plantdis/issues/135) | Initialise Firebase only when necessary so that the app runs on desktop platforms, particularly Linux, and add local guest support for Windows and Linux. | Hanxiao Ma | Large | Completed |
| 3 | [Issue #136: tflite_flutter is not working on Windows](https://github.com/spsaswat/plantdis/issues/136) | Replace the deprecated `tflite_flutter` package with `flutter_litert` to fix the failure to load the TensorFlow Lite library on Windows. | Hanxiao Ma | Medium | Completed |
| 4 | [Issue #137: MacOS load model issue during detection process](https://github.com/spsaswat/plantdis/issues/137) | Apply the detection, background detection and leaf segmentation models on macOS so that detection runs. | Development Team | Medium | Completed |
| 5 | [Issue #138: AI suggestion fall back](https://github.com/spsaswat/plantdis/issues/138) | Provide built-in suggestions for each disease so that the app still returns advice when the AI service fails. | Yubin Zhan | Small | Completed |
| 6 | [Issue #140: Replace the current Gemini model with Gemma](https://github.com/spsaswat/plantdis/issues/140) | Switch the AI suggestions to a Gemma-first Google flow, and load the API keys from a configuration file that is bundled with each platform's build. | Yubin Zhan | Small | Completed |
| 7 | [Issue #139: Test the app](https://github.com/spsaswat/plantdis/issues/139) | Test the app with the client's test images and make sure the label order and model names match the client's specification, for example the potato label order. | Development Team | Medium | Completed |
| 8 | [Issue #141: Background detection TFLite load issue](https://github.com/spsaswat/plantdis/issues/141) | Fix the failure to load the background detection model, which caused the leaf probability to always be 70%. | Hanxiao Ma | Small | Completed |
| 9 | [Issue #142: Have firebase toggle](https://github.com/spsaswat/plantdis/issues/142) | Add a "Save data on cloud" switch, on by default, below guest mode. When it is on, login, Google sign-in and guest mode use Firebase; when it is off, only guest mode without Firebase is shown. | Yubin Zhan | Medium | Completed |
| 10 | [Issue #143: Always use guest mode in Linux app](https://github.com/spsaswat/plantdis/issues/143) | Use guest mode on Linux and hide the login and Google buttons. | Hanxiao Ma | Small | Completed |
| 11 | [Issue #144: Right overflowed issue on Android app](https://github.com/spsaswat/plantdis/issues/144) | Fix the layout overflow on the right side of the Android app. | Hanxiao Ma | Small | Completed |
| 12 | [Issue #145: Segmentation did not run automatically in guest mode](https://github.com/spsaswat/plantdis/issues/145) | Make segmentation start automatically in guest mode after an image is selected, as it does in cloud mode. | Hanxiao Ma | Small | Completed |
| 13 | Data Labelling | Label plant leaf images for future model development. | All team members | Ongoing | In Progress |

### PBI Planning Notes

The sprint began with Milestone 2 (Localization storage for guest) and was extended with Milestone 3 (Desktop Model Update and bugfix) and Milestone 4 (MobileApp feature optimise) as the client's feedback in Weeks 7 and 8 produced new issues. Issues #142 to #145 came directly from the Week 8 desktop demonstration, where the client asked for a Local Mode switch, local-only mode on Linux, and fixes for the mobile error and the desktop app not processing automatically.
