## Sprint Product Backlog Items (PBIs)

| Priority | PBI | Description | Owner | Estimate | Status |
|---:|---|---|---|---|---|
| 1 | [Issue #148: Drone Image Batch Processing](https://github.com/spsaswat/plantdis/issues/148) | Analyse and design a workflow that allows users to manually identify leaves in a drone image and submit them for batch segmentation and disease analysis. | Development Team | Large | In Progress |
| 2 | Sub Issue #1: Segmentation Mode Selection | Allow users to select the appropriate segmentation mode before beginning the drone-image labelling workflow. | Yubin Zhan | Medium | Planned |
| 3 | Sub Issue #2: Manual Rectangle Labelling | Allow users to draw, review, edit, and remove rectangular labels around individual leaves in a drone image. | Yubin Zhan | Large | Planned |
| 4 | Sub Issue #3: Batch Processing | Convert the selected leaf regions into a structured batch request and process them together. | Hanxiao Ma | Large | Planned |
| 5 | Sub Issue #4: Result and Status Presentation | Display the processing status, a summary result for the drone image, and separate results for successfully analysed leaves. | Hanxiao Ma | Medium | Planned |
| 6 | Data Labelling | Allocate and complete plant-disease data labelling tasks to support future model development and evaluation. | All team members | Ongoing | In Progress |
| 7 | Client Design Confirmation | Refine the proposed workflow, conduct an internal review, and email the mature design or prototype to the client for written feedback. | Zongjing Han | Small | Planned |

### PBI Planning Notes

Issue #148 was initially presented as one large feature. After analysing its scope, the team determined that it involved several independent functions, including image validation, segmentation-mode selection, image persistence, manual labelling, batch-request construction, processing-status presentation, and result presentation.

The issue was therefore divided into smaller PBIs so that responsibilities, effort estimates, acceptance criteria, and progress could be managed more effectively.