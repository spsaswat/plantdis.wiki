## Meeting Overview

- **Date:** Sep 28, 2026
- **Participants:** Yubin Zhan, Hanxiao Ma, Sharma Mukul, Zongjing Han, Saswat Panda
- **Meeting purpose:** Review the CI/CD implementation and mask-file analysis workflow, evaluate current processing performance, discuss model-related issues with the client, and confirm the next data labelling and bug-fixing tasks.

## Meeting Discussion Summary

The team demonstrated the completed CI/CD workflow and the integration of the mask files provided by the client into the PlantDis application. The initial test used a file containing **702 masks**. The application successfully processed the masks at approximately **one mask per second**, taking around **15 minutes** to complete the full analysis.

Although the processing workflow functioned correctly, the generated analysis results were incorrect. After discussion with the client, it was confirmed that the issue was related to the current model rather than the mask-processing workflow. The client explained that their team is currently working on an updated model and expects to provide it during the coming week. Once received, the team will integrate the new model into the application and test the analysis again. The client also requested that the team measure and report the time required to analyse a complete mask file using the updated workflow.

The team also reviewed issues identified through the CI/CD pipeline. Several bugs were detected and addressed during the week. These included bugs related to features developed this semester as well as failures in unit tests inherited from the previous project team.

Hanxiao further optimised the mask-file analysis workflow. The original processing time of approximately 15 minutes for the 702-mask test file was reduced to approximately **3 minutes**. This improvement was achieved by removing unnecessary rendering operations during analysis and removing a legacy setting from the previous team that forced a **100 ms delay between individual analyses**. The optimisation prioritises processing performance over unnecessary intermediate UI rendering while preserving the required analysis functionality.

Finally, the client assigned a new data labelling task. Each team member was allocated **five new images/items for annotation**, and the labelling workload has been distributed across the team.

## Stakeholder Engagement

The client reviewed the current mask-file analysis workflow and confirmed that the processing pipeline itself was functioning as expected. However, the current model produced incorrect analysis results. The client informed the team that their group is working on an updated model and will provide it during the coming week.

The client specifically requested performance information for analysing a complete mask file. The team will therefore benchmark the workflow again after integrating the new model and provide the client with the measured processing time.

The client also provided additional plant data for annotation and requested that each team member complete five new labelling tasks.

## Risks and Responses

- **Incorrect model outputs:** The current model produces incorrect results even though the mask-processing workflow operates successfully. The team will integrate and validate the updated model once it is provided by the client.
- **Mask-processing performance:** Processing 702 masks initially required approximately 15 minutes, which could limit the usability of larger batch analyses. The workflow was optimised by removing unnecessary rendering and the legacy 100 ms delay, reducing processing time to approximately 3 minutes.
- **Regression and legacy test failures:** CI/CD identified bugs in both newly developed functionality and unit tests inherited from the previous team. The team continued fixing these issues to improve overall application reliability.
- **Dependency on client model delivery:** Further validation of analysis accuracy depends on receiving the updated model from the client. In the meantime, the team will continue with bug fixing, CI/CD validation, performance improvements, and data labelling.

## Action Items

<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>Action Items</span></h2>
Action Item | Owner | Status
-- | -- | --
Provide the updated disease-analysis model. | Client | Pending
Integrate the updated model into PlantDis and verify the analysis results. | Team | Pending
Benchmark and record the processing time for a complete mask file using the updated model. | Team | Pending
Continue validating the optimised mask-file processing workflow. | Hanxiao Ma | In Progress
Continue fixing bugs and unit-test failures identified through CI/CD. | Team | In Progress
Complete five newly assigned data labelling tasks per member. | All Team Members | In Progress

</body></html><!--EndFragment-->
</body>
</html>

## Reflection and Improvement

This week demonstrated the value of CI/CD not only as a deployment mechanism but also as a practical quality-control process. The pipeline helped the team identify bugs in newly developed functionality as well as legacy unit-test issues, allowing problems to be detected and addressed earlier.

The mask-file performance optimisation also showed the importance of reviewing inherited implementation decisions rather than assuming that existing behaviour should be preserved. Removing unnecessary rendering and the legacy 100 ms delay reduced the processing time for the 702-mask test file from approximately 15 minutes to approximately 3 minutes, representing a significant improvement in batch-analysis efficiency.

At the same time, the incorrect model outputs highlighted the need to distinguish between **application workflow correctness** and **model prediction correctness**. Going forward, the team will evaluate these separately: CI/CD and application tests will be used to validate software reliability, while the updated client-provided model and representative mask files will be used to validate analysis accuracy and end-to-end performance.