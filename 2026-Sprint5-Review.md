## Sprint Review

### Sprint Goal Review

Sprint 5 delivered a functional automatic segmentation workflow using a test segmentation model. The workflow can automatically identify leaf regions, allow users to review and correct the generated masks, and pass individual segmented leaves to the disease detection model.

The implementation includes brush and eraser tools for correcting segmentation results and supports importing existing .npy mask files. The client reviewed the feature and was satisfied with its current functionality.

The team also continued labelling newly captured plant images for future drone-specific model training. Each member was allocated a separate image folder. However, testing of the existing disease detection model revealed classification errors, including a pepper leaf being incorrectly classified as a peach leaf.

The team investigated the possible causes of these errors and identified rectangular annotations as a potential data-quality risk. Since rectangles do not follow curved leaf boundaries, they may include irrelevant background areas in the training data. The client accepted the team’s proposal to change manual segmentation to brush-based outline annotation and confirmed that future data labelling could be performed directly within PlantDis.

The team also created Issue #157 to align the README with the Minimum Information Model. The client’s README review spreadsheet was attached as supporting material, and an initial implementation was linked through commit 123f3f2. The issue remains open for further verification and completion.

### Completed Work

Implemented the automatic segmentation workflow under Issue #155.

Added brush and eraser tools for correcting generated masks.

Added support for importing and editing existing .npy mask files.

Passed individual segmented leaves to the disease detection workflow.

Demonstrated the automatic segmentation feature to the client.

Received positive client feedback on the implementation.

Allocated newly captured plant-image folders among team members.

Identified a potential relationship between annotation quality and model accuracy.

Obtained client approval for brush-based manual segmentation.

Created Issue #157 and attached the client’s README review spreadsheet.

Began aligning the README with the Minimum Information Model.

### Incomplete or Continuing Work

Data labelling remains in progress because of the volume of newly captured images.

The final drone-specific Mask R-CNN model has not yet been trained.

The current automatic segmentation feature still uses a test model.

The in-app data-labelling and mask-export workflow requires further development.

Issue #157 remains open while missing README information is reviewed and verified.

### Stakeholder Feedback

The client was satisfied with both the manual segmentation demonstration in Week 3 and the automatic segmentation implementation reviewed in Week 5.

The client accepted the team’s concern that rectangular annotations might reduce dataset quality and approved the proposed transition to brush-based leaf outlining. The client also confirmed that future data labelling could be performed within the PlantDis application.

For the README, the client provided a review spreadsheet that gave the team a structured basis for identifying missing information and improving the project documentation.

### Sprint Outcome

The main functional objective of Sprint 5 was achieved: an editable automatic segmentation workflow was implemented and positively reviewed by the client. The Sprint also produced two important directions for future development—a brush-based in-app data-labelling workflow and a more complete README aligned with the Minimum Information Model.

The final drone-specific segmentation model was not developed during this Sprint. Instead, Sprint 5 established the functionality, data preparation and documentation foundations required for its future development.