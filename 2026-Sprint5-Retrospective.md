## Sprint Retrospective

### What Went Well

- The automatic segmentation feature was implemented and demonstrated within the Sprint.
- The client was satisfied with the automatic segmentation workflow.
- Brush and eraser tools provided a practical response to inaccurate automatic segmentation.
- Responsibilities were divided effectively: Hanxiao Ma focused on automatic segmentation while the other members continued data labelling.
- The team did not simply accept incorrect model outputs; it investigated the possible relationship between model accuracy and training-data quality.
- The team proactively raised the annotation-quality concern with the client and obtained approval for a revised approach.
- The client’s README feedback was converted into a traceable GitHub issue with supporting material, sprint allocation and milestone tracking.

### What Could Be Improved

- The suitability of rectangular annotations should have been evaluated before large-scale data labelling began.

### What We Learned

- A technically functional workflow does not guarantee accurate model results; model performance also depends on the quality of its training data.
- Rectangular annotations may be unsuitable when the object boundary is irregular or curved.
- Human correction remains necessary when an automatic segmentation model is still experimental.
- The same brush and eraser components can support automatic mask correction, manual segmentation and future data labelling, reducing duplicated development effort.
- A README is part of the maintainable product and should contain sufficient information for users and contributors to install, understand, validate and maintain the application.

### Improvements for the Next Sprint

- Define a consistent brush-based data-labelling guideline before continuing large-scale annotation.
- Continue obtaining written client confirmation for changes that affect implementation or project scope.
- Training a truly usable drone-specific Mask R-CNN model.