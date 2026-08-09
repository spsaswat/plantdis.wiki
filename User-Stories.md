## Updated User Stories

### Change Summary

The original project scope focused primarily on analysing individual plant or leaf images. Following the discussion of Issue #148, the scope was expanded to include drone images containing multiple leaves.

The existing user stories do not need to be removed. Instead, the following user stories should be added to represent the new batch-processing workflow.

### Epic: Drone-Image Batch Processing

**As a plant researcher, I want to identify and analyse multiple leaves within a drone image so that I can obtain disease-analysis results efficiently without processing each leaf manually as a separate image.**

### US-1: Drone Image Selection and Validation

**As a plant researcher, I want to select and validate a drone image so that I can confirm that the image is suitable before beginning the labelling and analysis process.**

#### Acceptance Criteria

- The user can select a drone image from the desktop application.
- The selected image is displayed successfully.
- The system informs the user if the image cannot be loaded or processed.
- The user can replace an incorrectly selected image.

### US-2: Segmentation Mode Selection

**As a plant researcher, I want to select the drone-image segmentation mode so that the application can use the appropriate workflow for an image containing multiple leaves.**

#### Acceptance Criteria

- The available segmentation modes are clearly displayed.
- The user can select the drone-image processing mode.
- The selected mode determines which labelling and processing workflow is opened.

### US-3: Manual Rectangle Labelling

**As a plant researcher, I want to draw rectangular boxes around individual leaves in a drone image so that I can specify which leaves should be analysed.**

#### Acceptance Criteria

- The user can draw multiple rectangular boxes on the image.
- Each rectangle represents one leaf to be analysed.
- The rectangles remain visible while the user reviews the image.
- The system does not accept invalid or empty selections.

### US-4: Label Review and Editing

**As a plant researcher, I want to review, resize, move, or remove selected rectangles so that I can correct inaccurate leaf selections before submitting the image.**

#### Acceptance Criteria

- The user can review all created rectangles.
- The user can edit an incorrectly positioned rectangle.
- The user can remove an unwanted rectangle.
- The user can confirm the final set of labelled leaves before submission.

### US-5: Batch Segmentation Request

**As a plant researcher, I want the selected leaf regions to be converted into a structured batch request so that all selected leaves can be processed consistently.**

#### Acceptance Criteria

- Each confirmed rectangle is represented in the batch request.
- The request retains a relationship between the original drone image and its selected leaves.
- Invalid or incomplete requests are not submitted.
- The batch request can be accepted by the processing component.

### US-6: Processing Status

**As a plant researcher, I want to see the status of the batch-processing request so that I know whether the analysis is waiting, processing, completed, or unsuccessful.**

#### Acceptance Criteria

- The application shows when batch processing has started.
- The current processing status is visible to the user.
- The user receives a clear message if processing fails.
- The user is notified when results are available.

### US-7: Batch and Individual Results

**As a plant researcher, I want to view a summary for the drone image and an individual result for each successfully analysed leaf so that I can understand both the overall batch and the detailed results.**

#### Acceptance Criteria

- The result list displays the drone image as one summary entry.
- Each successfully analysed leaf has a separate result entry.
- Opening the drone-image entry displays the batch summary.
- The batch summary provides links to the individual leaf results.
- Failed leaf analyses are clearly identified or excluded according to the agreed design.

