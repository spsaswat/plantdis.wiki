## Sprint Product Backlog Items (PBIs)

| Priority | PBI | Description | Owner | Estimate | Status |
| ---: | --- | --- | --- | --- | --- |
| 1 | [Issue #155: Add Auto Segmentation](https://github.com/spsaswat/plantdis/issues/155) | Implement an automatic segmentation workflow that identifies individual leaves and passes each segmented leaf to the disease detection model for analysis. | Hanxiao Ma | Large | Completed |
| 2 | Automatic Mask Editing | Allow users to review and correct automatically generated masks using brush and eraser tools before disease analysis. | Hanxiao Ma | Large | Completed |
| 3 | Existing Mask Import | Allow users to load an existing `.npy` mask, decide whether it requires editing, and submit the confirmed leaf masks for analysis. | Hanxiao Ma | Medium | Completed |
| 4 | Plant Image Data Labelling | Allocate newly captured plant-image folders among team members and complete annotations for future drone-specific Mask R-CNN training. | All team members | Ongoing | In Progress |
| 5 | Model and Annotation Quality Investigation | Investigate incorrect disease classifications and assess whether rectangular annotations introduce irrelevant background data into the training dataset. | All team members | Medium | In Progress |
| 6 | Brush-Based Manual Segmentation | Replace rectangular manual labelling with freehand brush-based annotation and eraser-based correction to produce more accurate leaf masks. | Hanxiao Ma | Large | Planned |
| 7 | In-App Data-Labelling Workflow | Adapt the manual segmentation functionality so that future data labelling can be completed directly within the PlantDis application. | All team members | Large | Planned |
| 8 | [Issue #157: Align the README with the Minimum Information Model](https://github.com/spsaswat/plantdis/issues/157) | Review and update the README to improve information about the application’s purpose, installation, inputs, outputs, validation, technical structure, version history and references. | All team members | Large | In Progress |
| 9 | README Requirements and Client Confirmation | Review the client’s spreadsheet, identify missing information, and obtain confirmation for technical or validation content before closing Issue #157. | All team members and client | Medium | In Progress |

