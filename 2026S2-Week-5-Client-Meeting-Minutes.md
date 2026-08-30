## Meeting Overview

- **Date:** Aug 24, 2026
- **Participants:** Yubin Zhan, Hanxiao Ma, Sharma Mukul, Zongjing Han, Saswat Panda
- **Meeting purpose:** To review the automatic segmentation implementation, discuss improvements to the segmentation and data-labelling workflows, and plan the alignment of the PlantDis README with the proposed Minimum Information Model.

## Meeting Discussion Summary

The client reviewed the implementation of the automatic segmentation feature and was satisfied with its current functionality.

The team explained its concerns about the current model and the quality of the existing labelled data. In particular, rectangular annotations may contain background areas outside the curved boundaries of leaves. These irrelevant areas could introduce noise into the training data and reduce model accuracy.

After discussing the issue, the client agreed that the manual segmentation feature should also be changed from rectangular selection to freehand brush-based annotation. Users will be able to trace the actual outline of a leaf using the brush and remove incorrect areas using the eraser.

The client also confirmed that future data labelling could be completed directly within the PlantDis application. The brush-based manual segmentation workflow could therefore serve both application users and team members preparing accurate leaf masks for model training.

The meeting also covered improvements to the project documentation. The current PlantDis README needs to be reviewed and aligned with the proposed Minimum Information Model. The purpose is to provide users and contributors with consistent information about how to understand, install, use, validate and maintain the application.

## Stakeholder Engagement

The client directly tested the automatic segmentation feature and provided positive feedback on its implementation.

The team proactively communicated its concerns about the current model and explained the relationship between annotation quality and model performance. The client responded to this concern by approving a change to the manual segmentation method and confirming the future use of PlantDis as a data-labelling platform.

The client also provided a README review spreadsheet to guide the documentation update. The team converted this feedback into a traceable GitHub issue with defined documentation requirements, supporting material, sprint allocation and milestone tracking.


## Risks and Responses
Rectangular manual segmentation may produce inaccurate masks containing irrelevant background areas. Manual segmentation will be changed to brush-based outline annotation.

Freehand annotations may contain drawing errors. An eraser tool will allow users to remove incorrectly labelled areas.

Unverified README content could mislead users about installation, supported inputs or model performance. Technical information and validation claims will be checked against the implementation and confirmed with the client before the issue is closed.

## Action Items

| Action item                                                         | Owner                         | Status      |
| ------------------------------------------------------------------- | ----------------------------- | ----------- |
| Replace rectangular manual segmentation with brush-based annotation | Hanxiao Ma            | In progress     |
| Continue preparing data for drone-specific Mask R-CNN training      | All team members              | In progress |
| Use the client’s spreadsheet to identify missing README information(GitHub Issue #157) | All team members                  | In progress |

## Reflection and Improvement

The team learned that the mask-editing tools developed for automatic segmentation could also be reused for manual segmentation and future data labelling. This reduces duplicated development work and creates a more consistent workflow within PlantDis.

The meeting also highlighted that project documentation should be treated as a maintainable product component rather than a one-time deliverable. Converting the client’s spreadsheet feedback into GitHub Issue #157 made the requirements traceable and connected the documentation work to the sprint and project milestone.

For future work, broad client requests should be converted into clearly scoped issues with acceptance criteria, assigned responsibilities and supporting evidence. Technical claims and important development decisions should also receive written client confirmation before being treated as the basis for implementation or documentation.


