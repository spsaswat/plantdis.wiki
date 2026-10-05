## Sprint Product Backlog Items (PBIs)

| Priority | PBI | Description | Owner | Estimate | Status |
| ---: | --- | --- | --- | --- | --- |
| 1 | [Issue #158: Add visual help to mask editing screens](https://github.com/spsaswat/plantdis/issues/158) | Add illustrated, step-by-step help guides to the mask editor for drawing masks manually and for reviewing automatically generated masks. Created after the tutor suggested a guide page or virtual demonstration. | Hanxiao Ma | Medium | Completed |
| 2 | [Issue #160: Add CI build checks for iOS, Windows, macOS, and Linux](https://github.com/spsaswat/plantdis/issues/160) | Extend GitHub Actions, which previously ran only static analysis and an Android debug build, with debug build checks for iOS, Windows, macOS and Linux. | Hanxiao Ma | Medium | Completed |
| 3 | [Issue #161: Fix Flutter test failures and add tests to CI](https://github.com/spsaswat/plantdis/issues/161) | Fix the failing Flutter tests, including tests inherited from the previous team, and run the test suite in CI. | Hanxiao Ma | Medium | Completed |
| 4 | [Issue #162: CI/CD & Unit Test set up](https://github.com/spsaswat/plantdis/issues/162) | Parent task for the platform build CI/CD flow and unit tests for new features. | Hanxiao Ma/ Yubin Zhan | Large | Completed |
| 5 | [Issue #164: SAM mask import rejects files with more than 512 masks](https://github.com/spsaswat/plantdis/issues/164) | Remove the 512-mask limit so that the client's 702-mask SAM file can be imported. | Hanxiao Ma | Small | Completed |
| 6 | [Issue #165: Drone batch processing gets slower as it runs](https://github.com/spsaswat/plantdis/issues/165) | Speed up processing of large mask files by removing unnecessary rendering during analysis and a legacy 100 ms delay between analyses. | Hanxiao Ma | Medium | Completed |
| 7 | [Issue #166: AI Suggestion fails: gemma-3-27b-it retired from Gemini API](https://github.com/spsaswat/plantdis/issues/166) | Replace the retired Gemini/Gemma models used for AI suggestions with `gemini-flash-latest`. | Hanxiao Ma | Small | Completed |
| 8 | [Issue #157: Align the README with the Minimum Information Model](https://github.com/spsaswat/plantdis/issues/157) | Carried over from Sprint 5. Continue revising the README against the client's review spreadsheet, including documentation of how the validation can be reproduced, and close the issue. | Yubin Zhan | Large | Completed |
| 9 | [Issue #159: Integrate the Mask R-CNN model](https://github.com/spsaswat/plantdis/issues/159) | Integrate the client-provided Mask R-CNN model into the desktop app for leaf segmentation and let users edit the resulting masks. Waiting for the updated model from the client. | Development Team | Large | Planned |
| 10 | Mask-File Benchmark | After integrating the updated model, measure and report to the client the time needed to analyse a complete mask file. | Development Team | Small | Planned |
| 11 | [Issue #163: Data Labeling](https://github.com/spsaswat/plantdis/issues/163) | Label the newly assigned drone images from the DJI Teaching Bay trip 3 folder for future model development and evaluation. | All team members | Ongoing | In Progress |

### PBI Planning Notes

Issue #160 and Issue #161 were created in the Week 7 meeting after the tutor suggested improving CI/CD and the client agreed. The tutor's further suggestion to improve the visual design of the application (background colours, font sizes) was agreed to be lower priority and was left as an optional enhancement.

Issue #157 was started in Sprint 5 and remained open at its end. It was adjusted further in Sprint 6 and closed on 21 September.

Issue #159 depends on the client delivering the updated model, so it was planned but could not be started in this sprint.
