# Future Road Map (2026)

The 2026 work moved PlantDis from single-leaf photos to drone images, and the main open work is now in the models. This page lists the directions for the next stage. The 2025 team's general roadmap is kept on the [Future Road Map (2025)](https://github.com/spsaswat/plantdis/wiki/Future-Road-Map) page.

## 1. Segmentation Model

The automatic segmentation still uses a test model, and a new version needs to be trained to improve the accuracy of the masks (Issue #159).

- **Depth information:** consider adding depth information, for example the distance of each leaf from the camera, to help separate leaves.
- **Use the sequence of drone photos:** the client pointed out that a drone takes photos continuously along its path. A leaf that is not masked correctly in one photo may be masked correctly in the next photo, so results from neighbouring images could be combined.

## 2. Disease Detection Model

The current disease detection model was trained on photos taken with a phone, where a single large, clear leaf is the subject. The images analysed now are taken in batches by a drone, so they look different from the training data.

- A new model is being trained.
- More labelled drone images are likely to be needed to train it, so data labelling continues (Issue #163).
