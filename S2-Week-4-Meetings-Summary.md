### **Date**
Aug 13, 2025

### **Participants**
Haoxiang Wang, Runfeng Li, Yifan Jiang, Xiaoyu Li, Yuqian Zhang, Jinwen Wu, Saswat Panda (Client), Ethan Teber-Rossi (Tutor)

### **Goals**
1.  Review Sprint 4 outcomes with the tutor and discuss improvements to project management processes.
2.  Confirm the detailed machine learning model workflow with the client and sync on project progress.
3.  Define follow-up tasks and team assignments for Sprint 5 based on the feedback received.

---
### **Discussion Topics**

| Time | Item | Presenter | Notes |
| :--- | :--- | :--- | :--- |
| **Start of the Day Team Meeting** (10:00-10:30) | 1. Review feedback from Sprint 4.<br>2. Prepare discussion points and materials for the day's meetings. | All Team Members | - The team internally discussed the feedback received after last week's Sprint 4 review meeting.<br>- They clarified the goals for today and prepared presentation content and a list of questions for the meetings with the tutor and client. |
| **Tutor Meeting**(12:00-13:00) | 1. Review of Sprint 4 outcomes.<br>2. Discussion on project management processes.<br>3. Sync on Sprint 5 progress. | Team & Tutor | - The team briefly reviewed the completion status of Sprint 4 with the tutor.<br>- The tutor provided several key points of feedback regarding project management:<br>  • **Risk Management:** While risks are being considered, they are not well-documented. A formal risk log needs to be added.<br>  • **Velocity Tracking:** The team is not currently tracking its development velocity. The tutor recommended starting to capture this to help with more accurate sprint planning in the future.<br>  • **Backlog Refinement:** The backlog needs more structure. Tasks should be broken down into user stories with a clear "Definition of Done" for each.<br>  • **Task Delegation:** There is a need to ensure tasks are delegated more evenly across all team members.<br>- The team also synced on the initial progress of Sprint 5. |
| **Client Meeting**(13:15-14:15) | 1. Confirm model processing steps.<br>2. Sync on sub-team progress. | Team & Client | - The team confirmed  the four core steps of the app's image processing model with the client:<br>  1.  **Background Detection:** The model first identifies whether the image contains a valid leaf or an invalid background.<br>  2.  **Leaf Segmentation:** If it's a leaf, the segmentation model precisely isolates its outline from the background, ensuring subsequent analysis focuses on a single leaf.<br>  3.  **Leaf Species Identification:** Determines the specific plant species of the leaf.<br>  4.  **Disease Identification:** After identifying the leaf species, it finally identifies the specific disease.<br>- The team updated the client on the work progress of each sub-team. The client expressed satisfaction with the clarified model workflow and provided guidance. |
| **End of the Day Team Meeting** | 1. Summarize meeting feedback.<br>2. Assign follow-up tasks.<br>3. Update project documentation. | All Team Members | - The team discussed and absorbed all the feedback from the tutor and client.<br>- **Immediate Action:** The team has already created the project's risk log based on the tutor's recommendation.<br>- Team members divided the work to start refining the descriptions of backlog issues to be more specific.<br>- The work plan for each sub-team for the upcoming week was clarified. |

---
### **Action Items**
1.  **Risk Log:** Create and continuously maintain a project risk log.
2.  **Backlog Refinement:** Refactor backlog tasks into detailed user stories, each with a clear "Definition of Done".
3.  **Velocity Tracking:** Start recording and tracking the team's development velocity for future sprint planning.
4.  **Data Team:** Continue with documentation(risk log and meeting minutes), test models, and advance progress on issues.
5.  **ML Team:** Focus on training the segmentation and disease detection model.
6.  **Flutter Team:** Plan upcoming tests, finalize UI modifications, and prepare for the integration of the segmentation model.

---
### **Feedback**
* **Tutor:** The tutor's feedback was highly constructive, focusing on improving the team's project management practices, including risk documentation, backlog refinement, and velocity tracking.
* **Client:** The meeting with the client was productive, successfully clarifying a complex technical process into clear steps, which provides a solid direction for future development.
* **Team:** The team was responsive to feedback, taking immediate action (such as creating the risk log), and has established a clear plan for the next phase of work.