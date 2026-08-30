## Meeting Overview

- **Date:** Aug 17, 2026
- **Participants:** Yubin Zhan, Hanxiao Ma, Sharma Mukul, Zongjing Han, Saswat Panda
- **Meeting purpose:** 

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



## Action Items

Task | Owner | Status
-- | -- | --
Implement the automatic segmentation workflow under Issue #155 | Hanxiao Ma | In progress
Continue labelling the assigned plant images | Yubin Zhan, Mukul and Zongjing Han | In progress
Integrate the final drone-specific model | Team and client | Pending model training
Validate automatic segmentation and mask-editing results | Team and client | Pending


