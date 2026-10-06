# Future Road Map

PlantDis has moved from single-leaf photos to drone images, and the main open work is now in the models. This page lists the directions for the next stage.

## 1. Segmentation Model

The automatic segmentation still uses a test model, and a new version needs to be trained to improve the accuracy of the masks (Issue #159).

- **Depth information:** consider adding depth information, for example the distance of each leaf from the camera, to help separate leaves.
- **Use the sequence of drone photos:** the client pointed out that a drone takes photos continuously along its path. A leaf that is not masked correctly in one photo may be masked correctly in the next photo, so results from neighbouring images could be combined.

## 2. Disease Detection Model

The current disease detection model was trained on photos taken with a phone, where a single large, clear leaf is the subject. The images analysed now are taken in batches by a drone, so they look different from the training data.

- A new model is being trained.
- More labelled drone images are likely to be needed to train it, so data labelling continues (Issue #163).

## 3. Mask Editor

The brush size in the mask editor cannot be changed at the moment.

- **Adjustable brush size:** add a control to change the brush size, so that the editor suits leaves of different sizes and the outline of each leaf can be drawn more clearly.

## 4. Automatic Segmentation

- **Estimated running time:** when automatic segmentation is running, show the user the estimated time it will take, so that the user knows how long to wait.
