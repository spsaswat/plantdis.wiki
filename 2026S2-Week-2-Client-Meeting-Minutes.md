## Meeting Overview

- **Date:** Aug 3, 2026
- **Participants:** Yubin Zhan, Hanxiao Ma, Sharma Mukul, Zongjing Han, Saswat Panda
- **Meeting purpose:** Confirm the next development priority, discuss the requirements of GitHub Issue #148, present the team’s initial design ideas, and allocate data labelling work.

## Meeting Discussion Summary

### Development Task: GitHub Issue #148

During the Week 2 client meeting, the team discussed a new development task: [GitHub Issue #148](https://github.com/spsaswat/plantdis/issues/148).

Issue #148 focuses on developing a batch-processing workflow for drone images in the PlantDis desktop application. The proposed feature is intended to allow users to:

1. Select and validate a drone image.
2. Choose an appropriate segmentation mode.
3. Manually draw rectangular boxes around individual leaves in the image.
4. Review, edit, or remove the selected areas before submission.
5. Convert the labelled regions into a structured batch segmentation request.
6. Process multiple selected leaves as a batch.
7. Display the processing status to the user.
8. Generate a summary result for the original drone image and an individual result page for each successfully analysed leaf.

The result list would display the original drone image as a single summary entry, together with separate entries for the successfully analysed leaves. Opening the drone-image entry would show the batch summary and provide links to the individual leaf results.

### Client Feedback and Decisions

The team presented its initial workflow and design ideas for Issue #148 to the client. The client agreed with the overall direction, including the approach of manually selecting individual leaves from a drone image and submitting the selected regions for batch segmentation and disease analysis.

Based on this initial approval, the team decided to continue refining the design and implementation workflow. As the proposal was still at an early stage, the team would conduct further internal review before presenting it as a final solution.

Once a more mature design or functional development result became available, the team would send the client a detailed email explaining the proposed workflow and requesting further confirmation and feedback. This would also create a written record of the client’s decisions and expectations.

### Data Labelling Work Allocation

Data labelling work was allocated to each team member so that dataset development could continue alongside the work on Issue #148.

## Risks and Responses

One identified risk was that the scope of Issue #148 was too broad to be completed and monitored effectively as a single issue. The feature includes UI design, image interaction, data persistence, batch request construction, backend processing, status reporting, and result presentation.

To manage this risk, the team decided to divide the workflow into smaller GitHub issues. This would make it easier to assign responsibilities, estimate the required effort, define acceptance criteria, and monitor progress throughout the sprint.

Another risk was that the client’s initial verbal approval might not provide enough detail for full implementation. To reduce misunderstanding and possible rework, the team would document the mature workflow and send it to the client by email for written confirmation.

## Action Items

| Action Item | Owner | Due Date | Status |
|---|---|---|---|
| Further analyse the functional and technical requirements of Issue #148 | Yubin Zhan, Hanxiao Ma | During Week 2 | In Progress |
| Define responsibilities and acceptance criteria for the smaller issues | Team | During sprint planning | Planned |
| Complete the allocated data labelling work | Each team member | Before the next client meeting | In Progress |
| Internally review the updated design and development results | All team members | Before contacting the client | Planned |
| Email the mature workflow and development results to the client | Zongjing Han | After internal review | Planned |
| Record and incorporate the client’s written feedback | Team | After receiving the client’s response | Pending |

## Reflection and Improvement

The Week 2 meeting confirmed that the team’s proposed direction was consistent with the client’s expectations. Presenting the workflow at an early stage reduced the risk of investing significant development effort in an unsuitable design.

However, the team recognised that initial verbal approval alone was not sufficient for detailed implementation. The workflow needed to be documented more clearly, divided into manageable tasks, and supported by written client feedback.