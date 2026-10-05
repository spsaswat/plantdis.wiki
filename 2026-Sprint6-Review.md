## Sprint Review

### Sprint Goal Review

The Sprint Goal was partially achieved. The team added user guidance to the mask editor, built CI/CD that checks builds on five platforms and runs the test suite, and used the pipeline to find and fix bugs and legacy test failures. The client's 702-mask file was imported and processed end to end, and the processing time was reduced from about 15 minutes to about 3 minutes.

However, the analysis results for that file were incorrect. The client confirmed that the cause was the current model, not the mask-processing workflow. Integration of the updated model (Issue #159) therefore could not start in this sprint.

### Completed Work

- Added illustrated help guides to the mask editor for manual and automatic mask editing (Issue #158), following the tutor's suggestion for a guide page or virtual demonstration.
- Continued the README alignment with the Minimum Information Model from Sprint 5, adding documentation of how the validation can be reproduced, and closed Issue #157.
- Demonstrated the User Guidance feature in Week 7; the client and tutor were satisfied.
- Added CI build checks for iOS, Windows, macOS and Linux (Issue #160).
- Fixed the Flutter test failures, including failures in tests inherited from the previous team, and added the tests to CI (Issue #161, Issue #162).
- Fixed bugs found by the pipeline, including a Firebase SDK build problem with CMake 4 on Windows.
- Removed the 512-mask limit so that the client's 702-mask SAM file can be imported (Issue #164).
- Reduced the processing time of the 702-mask file from about 15 minutes to about 3 minutes by removing unnecessary rendering during analysis and a legacy 100 ms delay between analyses (Issue #165).
- Replaced the retired Gemini models used for AI suggestions with `gemini-flash-latest` (Issue #166).
- Demonstrated the CI/CD workflow and the client's mask-file analysis to the client in Week 8.

### Incomplete or Continuing Work

- Integration of the updated Mask R-CNN model (Issue #159) is waiting for the client to deliver the model.
- The processing time of a complete mask file has not yet been measured with the updated model, as the client requested.
- Data labelling of the newly assigned drone images (Issue #163) is in progress.
- The format and scope of a wider guide page or virtual demonstration still need to be defined; so far the guidance is provided as help in the mask editor.
- Optional visual design improvements were not started.

### Stakeholder Feedback

In Week 6 the client was satisfied with the Sprint 5 results and, with the tutor, agreed that an instruction guide would help new users. In Week 7 the client and tutor were satisfied with the User Guidance feature, and the client agreed with the tutor's proposal to prioritise CI/CD. In Week 8 the client confirmed that the mask-processing workflow worked as expected, that the incorrect results came from the current model, and that an updated model would be provided in the coming week. The client also asked the team to measure and report the time needed to analyse a complete mask file, and assigned new data labelling tasks.

### Sprint Outcome

The Sprint made the application more reliable and easier to use. CI/CD and tests now catch platform and regression problems early, batch analysis of large mask files is about five times faster, and new users have in-app guidance for the mask editor. The sprint also separated two questions that had been mixed together: whether the workflow is correct (now verified) and whether the model predictions are correct (waiting for the updated model).
