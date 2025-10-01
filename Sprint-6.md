# 1. Sprint Velocity
## Sprint 6 Burndown Graph
<img width="900" height="400" alt="sprint6 burndown" src="https://github.com/user-attachments/assets/444b98ad-bdac-4bfb-9c27-e3ccdc288c9d" />

# 2. Risks
[Consolidated-Risk-Log](https://github.com/spsaswat/plantdis/wiki/Consolidated-Risk-Log)

During the project closing phase, we recorded one of the following technical obstacles to track and resolve before delivery: **Local Integration Test Dependency Blockage**

* Status and Scope: In preparation for executing critical Integration Tests, the team attempted to introduce new external dependencies within the local development environment.

* Issue Recorded: This action resulted in a dependency conflict that temporarily prevents the project from launching successfully. Crucially, this issue is strictly local: the conflicted changes and dependencies have not been pushed to the shared repository or the final delivery branch.

* Completed Work: Notably, the project's Unit Tests and Widget Tests were both completed successfully, confirming the functional integrity of individual components.

* Open Item: The current focus is on isolating and resolving this local technical barrier. This is a necessary step to unlock the Integration Tests, ensuring the final deliverable has the confirmed capability for smooth system-level operation before handover.

# 3. Tasks
 - **Haoxiang Wang:** During Sprint 6, my main contributions were focused on testing, model improvement, and dataset validation: 1. I tested all button functionalities of the application and created a [*Test Case Document*](https://github.com/spsaswat/plantdis/wiki/Test-Case-Document) on the Wiki page to systematically record the results. 2. In response to client feedback on the poor performance of the corn segmentation model, I identified the issue in the model output, modified it, and retrained the model to resolve the problem. 3. I searched for and collected real plant leaf images from Australian farms to conduct additional testing and validation, ensuring the models are robust in real-world scenarios.  

- **Runfeng Li**: During Sprint 6, my main contributions were concentrated in three areas: 1. Documentation: I organized the meeting minutes and updated the Reflective Execution according to recent project adjustments and team feedback. 2. Web Optimization: According to client feedback, I modified and updated the core function illustration pictures on the webpage. For the final effect, please visit: [plantdis.github.io](https://plantdis.github.io/). 3. Poster & Pitch: I initiated the preparation for the pitch, creating the main PPT, and writing the video script that will be used in the pitch.

- **Jinwen Wu**: During Sprint 6, my contributions were primarily focused on enhancing core functionalities and improving application stability. The key achievements include:
1. Manual Segmentation Override: Implemented a crucial manual override feature. This enables users to initiate the leaf segmentation process on images even when the automated system initially fails to detect a plant, significantly improving the handling of edge cases.
2. Selectable Detection Models: Enhanced the analysis workflow by integrating a model selection interface. This grants users the flexibility to choose the most appropriate disease detection model for their specific needs, increasing the tool's versatility for expert users.
3. Testing and Quality Assurance: Developed a suite of unit and widget tests to ensure application robustness. This effort has resulted in significant test coverage for critical workflows, including image processing and model interaction, thereby reducing the risk of future regressions.

- **Yuqian Zhang**: During Sprint 6, I focused on documentation and pitch preparation.I contributed to maintaining and updating project documentation to ensure clarity and traceability of completed tasks. I also played a key role in preparing the pitch, helping structure the flow, refine key messages, and align the content with client expectations. In addition, I designed and produced the project poster, which visually summarized our objectives, workflow, and outcomes, ensuring that the material was professional and engaging for stakeholders.

- **Xiaoyu Li:** During Sprint 6, my main contributions focused on testing, model modification, and dataset validation: 1. In response to customer feedback regarding the poor performance of the apple segmentation model, I identified issues in the model output, modified them, and retrained the model to address the issues. 2. I searched and collected real plant leaf images from local Australian web pages. These images were used for additional testing and validation to ensure the model's robustness in real-world scenarios.

- **Yifan Jiang**: During Sprint 6, my main contributions centered on strengthening the testing framework for the application. I expanded unit tests for core data models, services, and utilities to ensure business logic correctness, developed comprehensive UI tests for key pages and widgets while addressing Firebase initialization issues with mock setups, and started integration and performance tests structure to validate app startup workflows. These efforts improved test coverage and application reliability, but there is still a need to improve the CI/CD code quality and variable reference judgment criteria.

# 4. Sprint 6 Review and Reflection
### 4.1. Sprint 6 Review Summary
The final Sprint 6 served as the definitive closure phase for the project, focusing intensely on consolidating deliverables, finalizing documentation, and preparing for the final presentation. Our retrospective covered key outcomes, lessons learned, and the critical path for formal project handover.

4.1.1. Team Deliverables and Individual Contribution Confirmation
As the concluding sprint, the team meticulously documented and confirmed the key tasks and outputs completed by each member during Sprint 6. This process ensured that all closing activities—including minor functional tweaks, final test reporting, and core document finalization—were thoroughly executed and accounted for, setting the stage for successful project delivery.

4.1.2. Plan vs. Outcome Delta Analysis (Project Convergence)
During the review, we conducted a deep-dive analysis comparing the Initial Project Plan with the Final Delivered Outcomes. This comparison not only verified the extent to which original project goals were met but also helped the team identify the gaps or deltas caused by factors such as client feedback or unforeseen technical challenges throughout the development lifecycle. This exercise provides invaluable data for future project management efforts.

4.1.3. Self-Assessment and Process Improvement Suggestions
The team engaged in an honest self-assessment and reflection session. Based on collective experience and observed collaboration patterns, we identified opportunities for process optimization. A key actionable recommendation moving forward is to mandate the creation and sharing of a Meeting Agenda prior to all scheduled meetings, aiming to increase efficiency and maintain a focused discussion trajectory.

4.1.4. Critical Next Steps and Upcoming Milestones
With the project officially closing, the immediate focus shifts to the final administrative and presentation tasks. The next few weeks will concentrate on the following critical milestones:
* Presentation Finalization: Dedicate efforts to completing the final version of the Poster and the Pitch (Presentation slides and Video Script).
* Delivery Plan Preparation: Prepare the detailed Delivery Plan documentation, which must clearly specify:
* Showcase Participation: Prepare for and participate in the official project Showcase event.
* Final Documentation: Complete all necessary administrative and reflective closure documents, including the formal Reflection summary and the Sprint Grade Case documentation.

---

### 4.2. Stakeholder Feedback and How It Was Addressed

During Sprint 6, stakeholders provided several pieces of feedback regarding the user experience and model accuracy. The main points and our corresponding solutions are as follows:
1. **Viewing Previously Processed Results **  
   - *Feedback:* When reviewing previously processed plant images, the system only displayed the plant selection step rather than the complete detailed report.  
   - *Resolution:* We updated the workflow so that the full AI-generated report is displayed alongside the plant selection option. Users can still override the detected plant, but they now have access to the full diagnostic results for better clarity.  
2. **Back Button and Default Segmentation Model **  
   - *Feedback:* Returning to the results page via the back button did not refresh the view with the latest output, and the default segmentation model was incorrectly set to TFLite instead of ONNX.  
   - *Resolution:* We implemented a refresh trigger on the back button to reload the latest results, and updated the default segmentation model to ONNX for consistency across sessions.  
3. **Model Detection Accuracy – Apple Leaves**  
   - *Feedback:* The model occasionally misclassified healthy regions of apple leaves, leading to inaccurate results.  
   - *Resolution:* We identified dataset limitations as the root cause and decided to incorporate additional apple leaf images into the training dataset. This will strengthen the model’s accuracy in distinguishing healthy tissue from diseased areas.  

---
### 4.3. Sprint Retrospective
**4.3.1 What went well**  
- **Full app delivery.** We completed the full development of the application, and a series of tests confirmed that all core functions are working correctly.  
- **Fast issue resolution.** We responded promptly to client feedback about inaccurate detection results. The issue was traced to an error in the Pepper disease detection model’s output format, and we quickly fixed it by adjusting the output and retraining the model.  
- **Well-organized documentation.** All project documents have been archived on the GitHub Wiki page, making them easy to access and reference at any time. 
 
**4.3.2 What didn’t**  
- **Limited interaction with client.** During meetings with the client, interaction was lacking. Most of the time the client asked questions and provided feedback, while we did not proactively provide enough explanations or context.  

**4.3.3 Actions**  
- **Proactive communication.** Prepare structured presentations or demos before client meetings, so the team can clearly explain progress, decisions, and challenges rather than only responding to questions.  
- **Meeting preparation.** Assign a rotating “meeting lead” role to ensure key talking points and updates are ready in advance, improving clarity and engagement.  
- **Encourage interaction.** Allocate time during meetings for the team to ask clarifying questions or share insights, making the communication two-way and more effective.  
