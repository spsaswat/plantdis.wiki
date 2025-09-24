## Date

Sep 24, 2025

## Participants

Haoxiang Wang, Runfeng Li, Yifan Jiang, Xiaoyu Li, Yuqian Zhang, Jinwen Wu, Saswat Panda (Client)

## Goals

* Sync with the Flutter, ML, and Documentation teams on recent progress.
* Present current application demo and model status to the client.
* Discuss next steps for model training and website updates.
* Define action items based on the client meeting.

## Discussion Topics

| Time        | Item                                        | Presenter      | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|-------------|---------------------------------------------|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Start of the Day Team Meeting** (10:00-10:30) | 1. Internal Progress Updates. <br> 2. Preparation for Client Meeting. | All Team Members | - **Flutter Team**: Confirmed that all models are now fully integrated. The required iOS26 update (released Sep 15) has been successfully implemented. A bug was fixed where images without leaves would still produce a segmentation result; the app now shows a "leaf not detected" message unless the user selects "manually override." A demo of this new functionality is ready for the client. <br> - **ML Team**: Identified an issue with the pepper leaf model's performance. The team is currently discussing the root cause and whether the model needs to be retrained. <br> - **Documentation Team**: Record and prepare the documentations for the project. |
| **Client Meeting** (13:00-14:00) | 1. Demo of Flutter App. <br> 2. Model Integration & Training Status. <br> 3. Webpage Image Modifications. | Team & Client  | - **Flutter**: The team presented the latest demo, highlighting the completed model integration and the fix for the leaf detection bug. The client was satisfied with the new "manually override" workflow. <br> - **ML**: The team informed the client about the performance issues with the pepper leaf model and explained that retraining might be necessary. The client understood and is awaiting the team's final decision. <br> - **Documentation**: The team discussed the webpage image change with the client.  |
| **End of Day Team Meeting** (16:00-16:30) | 1. Debrief on Client Feedback. <br> 2. Plan Next Steps. | All Team Members | - The team reviewed the positive feedback on the app demo. <br> - A decision was made to prioritize the investigation into the pepper leaf model. <br> - The documentation team was cleared to begin creating the new website graphics.                                                                                                                                                                                                                                                                                                                                                                                                         |

## Action Items

* **ML Team:** Conclude discussions on the pepper leaf model and decide whether to proceed with retraining. Update the client by the end of the week.
* **Documentation Team:** Design and create the new two-part graphic for the webpage as discussed with the client.
* **Flutter Team:** Continue with general testing and bug fixing for the integrated application.

## Feedback

* **Client:** The client is pleased with the Flutter team's progress, particularly the thoughtful solution to the leaf detection issue. They are supportive of the ML team taking the necessary time to resolve the model issue correctly.
* **Team:** The team has a clear path forward on immediate tasks and understands the priorities for the ML and documentation work streams.