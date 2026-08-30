## Meeting Overview

- **Date:** Aug 10, 2026
- **Participants:** Yubin Zhan, Hanxiao Ma, Sharma Mukul, Zongjing Han, Saswat Panda
- **Meeting purpose:** To review the manual segmentation implementation, discuss the accuracy of the existing disease detection model, and confirm the next data-labelling tasks for training a drone-specific Mask R-CNN model.

## Meeting Summary

The client reviewed the implementation of the manual segmentation feature and was satisfied with its current functionality.

The client identified the next major task as training a drone-specific Mask R-CNN model. To prepare the training dataset, the newly captured plant images must first be labelled. Each team member was therefore assigned one folder of images, and data labelling became the team’s main task for the week.

The team also tested the existing disease detection model using manually segmented leaves. The results showed a relatively high error rate. For example, a pepper leaf was incorrectly classified as a peach leaf, indicating that the model still requires further improvement.

Yubin Zhan suggested that the classification errors might be related to the quality of the existing training data. In the current labelled dataset, leaves were annotated using rectangular bounding boxes. Because leaf edges are usually curved, these rectangles include substantial background areas that do not belong to the leaves, potentially introducing noise into the training data.

Yubin proposed using freehand outline annotation to trace the actual shape of each leaf and generate cleaner masks. The team will confirm this annotation approach with the client before changing the current labelling method.

## Stakeholder Engagement

The client was satisfied with the manual segmentation feature.

The next priority is preparing labelled data for training a drone-specific Mask R-CNN model.

Each team member was assigned one folder of newly captured plant images for labelling.


## Risks and Responses

The existing disease detection model produced inaccurate classifications.

Rectangular annotations may include irrelevant background areas and reduce training-data quality.

Changing the labelling method may require existing images to be relabelled.

## Action Items
Action | Owner | Status
-- | -- | --
Complete the assigned image folder | All team members | In progress
Confirm whether freehand mask annotation should replace rectangular annotation | Team and client | Pending
Investigate the causes of incorrect leaf classification | All team members | In progress
Prepare labelled data for drone-specific Mask R-CNN training | All team members | In progress

## Reflection and Improvement

The team learned that successful feature implementation does not necessarily guarantee accurate analysis results. The quality of the model output also depends heavily on the quality and precision of the training data.

The team should evaluate both the software workflow and the underlying data when reviewing model performance. Any change to the annotation method should also receive written client confirmation before being used as the basis for further development.


