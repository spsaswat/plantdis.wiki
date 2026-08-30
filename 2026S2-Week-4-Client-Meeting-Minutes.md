## Meeting Overview

- **Date:** Aug 17, 2026
- **Participants:** Yubin Zhan, Hanxiao Ma, Sharma Mukul, Zongjing Han, Saswat Panda
- **Meeting purpose:** To confirm the requirements for the automatic segmentation workflow.

## Meeting Discussion Summary

The client requested the implementation of an automatic segmentation workflow, documented in GitHub Issue #155, Add auto segmentation. The task was assigned to Hanxiao Ma, while the other three team members continued working on data labelling.

The expected workflow allows the system to automatically identify individual leaves within an image and pass each segmented leaf to the disease detection model for separate analysis. This enables the application to identify potentially diseased leaves from a drone image.

The current implementation uses a test segmentation model to demonstrate the workflow and user interface. It is not yet the final drone-specific model.

The workflow also supports importing an existing mask stored as an .npy file. After the mask is loaded, the user can choose whether to edit it before submitting the segmented leaves for disease analysis.

To correct inaccurate automatic segmentation results, users can manually edit the generated mask using brush and eraser tools. The brush allows users to trace missing parts of a leaf and add them to the mask, while the eraser removes incorrectly segmented areas.

## Agreed Workflow

The user selects automatic segmentation.

The application asks whether to run the default model or use an existing mask.

If the user has a mask, the application loads the .npy mask file.

The application asks whether the user wants to edit the mask.

The user corrects the mask using the brush and eraser tools if necessary.

Each segmented leaf is passed separately to the disease detection model.

The application displays the analysis results for the individual leaves.

## Stakeholder Engagement

The client provided clear functional requirements for the automatic segmentation workflow. The team translated these requirements into a defined sequence covering model selection, mask loading, mask editing and disease analysis.

Responsibilities were clearly allocated during the meeting. Hanxiao Ma was assigned the automatic segmentation implementation, while the remaining members continued preparing labelled data for future model training.

## Risks and Responses

The test segmentation model may not accurately identify all leaves. Users will be able to manually correct the generated masks using brush and eraser tools.

Users may have masks generated outside the PlantDis application. The workflow will support loading existing .npy mask files.

## Action Items

Task | Owner | Status
-- | -- | --
Implement the automatic segmentation workflow under Issue #155 | Hanxiao Ma | In progress
Continue labelling the assigned plant images | Yubin Zhan, Mukul and Zongjing Han | In progress
Integrate the final drone-specific model | Team and client | Pending model training
Validate automatic segmentation and mask-editing results | Team and client | Pending

## Reflection and Improvement

The team learned that automatic segmentation should not rely entirely on model accuracy. Providing users with manual correction tools makes the workflow more reliable and allows the application to remain useful while the final drone-specific model is still being developed.

Dividing the team between feature development and data labelling also allowed both tasks to progress simultaneously. Future issues should continue to identify clear owners, expected workflows and current technical limitations.

