## 1. Meeting Records of Sprint 1

### [week 3 meeting](https://docs.google.com/document/d/1Vov19CUXsm4HVIbiS_1MgmH3hJE-PGuJ/edit?usp=share_link&ouid=103500761673592235004&rtpof=true&sd=true)

### [week 4 meeting](https://docs.google.com/document/d/1iiNTCHGYrtTQGPoVVlmn9m8kUt5fiPaV/edit?usp=share_link&ouid=103500761673592235004&rtpof=true&sd=true)

### [week 5 meeting](https://docs.google.com/document/d/1mcUJQRNXtVfuR12yoShdeVeoEe76KZY3/edit?usp=sharing&ouid=103500761673592235004&rtpof=true&sd=true)

### [week 6 meeting](https://docs.google.com/document/d/1CKbkgsmLsJa2jA46DFC9GtOpnStnT6tO/edit?usp=sharing&ouid=103500761673592235004&rtpof=true&sd=true)

## 2. Project Burndown Graph - Sprint 1:
![Burndown-Graph](https://github.com/user-attachments/assets/2008896b-a64c-47a0-9464-f870a3cb040f)


## 3. Sprint Review and Reflection
### 3.1. Sprint 1 Review Summary:
During our Sprint 1 Review, we presented the planning and execution progress of our project, highlighting our teamwork, stakeholder engagement, technical foundation, and deliverables.
1. Project Vision:
We showcased our GitHub wiki, which includes a comprehensive overview of our project’s technologies, team roles and responsibilities, application features, and vision. The tutor appreciated the clarity and completeness of our project vision. He suggested that we align it more closely with the provided project vision template. We have already incorporated this feedback and updated our wiki accordingly.
2. Personas, Scenarios, and User Stories:
Our use of personas and scenarios received positive feedback, especially the detailed and realistic scenario descriptions. Some improvements were suggested regarding the consistency of user story phrasing and formatting across personas. To be specific. We have addressed some formatting issues.
3. Team Structure and Roles:
We explained our sub-team setup: ML/CV Model Sub-team, Full Stack Development Sub-team, and Data Management Sub-team.
The tutor affirmed our current collaboration structure and suggested further role specialization—such as appointing a project manager to oversee overall progress and sub-team leads for internal task distribution. We are currently considering this refinement.
4. PBI, Estimation, Priority, Burndown chart, and Milestones
We presented our product backlog, milestone setup, task priority, and estimation strategies. The tutor reviewed our prioritization and tagging system in GitHub Issues and found them well-structured. Our burndown chart reflected steady progress during the sprint.
5. Meeting Minutes:
Although not graded, the tutor asked if we maintain meeting records. We confirmed that we create meeting minutes after each team discussion. The tutor recognized this as a good practice for tracking project progress and accountability.
6. Development Process, Demo & Progress:
We demonstrated our current GitHub commit history and branching strategy, including linked merge requests that reflect collaborative development. A working demo of our initial data labelling process was shown. We are currently labeling images using a custom solution provided by the client, which we found to be more effective than existing SAM-based tools like SALT.
7. Challenges:
Some challenges were discussed, including tool integration and setting up the dataset pipeline. However, the team has been collaborating effectively to address these issues or considering the issues in future iterations.
---

### 3.2. Stakeholder Feedback and How It Was Addressed

The team received valuable feedback from two key stakeholders during Sprint-1, which has been carefully considered for implementation in Sprint-2.

**Client 1 (Saswat Panda - APPN Research Officer, Machine Learning and Computer Vision)**  
- **Feedback:** The stakeholder expressed satisfaction with the team's progress in Sprint-1, particularly regarding the implementation of MobileNetV2. The model's impressive accuracy and inference speed were noted as excellent fits for the application's requirements. The initial dataset preparation was also commended as a strong foundation for future development. The stakeholder recommended implementing MaskRCNN as requested, with a focus on mobile deployment optimization. This would ensure efficient offline use while maintaining accuracy. Additionally, emphasis was placed on seamless ML model integration with the mobile app, including robust error handling and fallback mechanisms for limited connectivity scenarios. For Sprint-2, a detailed plan for model training, including timelines for fine-tuning and testing MaskRCNN on diverse datasets, was requested.  
- **Response:** The team acknowledges the positive feedback regarding MobileNetV2 and dataset preparation. For Sprint-2, the following actions will be implemented:  
  1. Prioritize MaskRCNN implementation and mobile deployment optimization  
  2. Integrate the model into the existing training pipeline  
  3. Develop comprehensive error handling and fallback mechanisms  
  4. Create a detailed training plan with specific timelines for fine-tuning and testing  

**Client 2 (Mr. Ming-Dao Chia - APPN Technical Officer)**
- **Feedback:** The stakeholder commended the team's progress in Sprint-1, particularly the image upload feature and Gemini integration for educational content. These developments were noted as aligning well with creating a practical, user-friendly field tool. Recommendations included refining Gemini-delivered content to be more concise and relevant, with seamless integration as quick summaries linked to diagnoses. Additionally, implementing a user feedback mechanism within the app was suggested to gather insights on usability and accuracy. For Sprint-2, the stakeholder requested a functional prototype that builds upon the image upload feature by integrating diagnosis functionality.  
- **Response:** The team will address these points in Sprint-2 through the following actions:  
  1. Refine Gemini content into concise, diagnosis-linked summaries  
  2. Implement a user feedback mechanism within the app  
  3. Develop a functional prototype integrating diagnosis with image upload  
  4. Conduct field-like testing to ensure reliability

---
### 3.3. Sprint Retrospective:
**What went well**
1. We discussed with clients and divided our team into three sub-teams, with each team’s responsibilities and tasks thoroughly discussed and planned. Every member clearly knows which module and specific work they are responsible for, ensuring a clear division of responsibilities throughout the project.
2. Team meetings are held every Tuesday, with all members attending punctually, which helps share progress updates and address potential issues in a timely manner. The client meeting is held every Tuesday at 1:30 P.M., the stakeholders are actively engaged and discussed real problem with us.
3. The team demonstrated excellent time management, as all assigned tasks were completed within the scheduled timeframe and the GitHub Issues closed timely.
4. Collaboration within each sub-team was smooth; whenever a member encountered a problem, others in the team stepped in to help resolve it.

**What didn’t**
1. During the task allocation process, although everyone was assigned clear tasks, the details of some tasks were not discussed sufficiently. This may lead to misunderstandings regarding task specifics during execution (incorrect user story scope).
2. Currently, communication between the three sub-teams is minimal. Although, in the early stages of the project, each sub-team’s tasks were relatively independent with low communication needs, as the project progresses, the interdependencies and integration requirements among the modules will gradually become more apparent. Some members are relatively not actively engaged.

**Actions**
1. In each meeting, review the assigned tasks and gather feedback from team members regarding the task descriptions and any issues encountered during execution. Adjust and provide clarifications in a timely manner.
2. Members from different sub-teams should increase communication by sharing their current work focuses and challenges to enhance mutual understanding.

---
### 3.4. Adjustments For Next Sprint
Based on the execution and review of the previous round of Sprint, our team conducted an in-depth analysis of the existing project processes and collaboration methods and formulated a number of optimization and adjustment strategies to ensure that the next round of Sprint can be carried out more efficiently and orderly.

1. **Determination of fixed meeting times:** We should try to fix the time of the weekly meeting on Tuesday (including the meeting with the tutor, the meeting with the client, and the meeting with the internal discussion of the group), in which the meeting of the group discussion can be held multiple times or combined into one according to the actual situation, try to avoid the meeting except Tuesday, and whenever encounter any problems, we can discuss it online through Teams.

2. **Modification of User Stories:** We should determine the specific classification of user roles for user stories, i.e. cases with similar personas can be simplified or merged and continue to supplement user stories cases according to the newly developed features in subsequent sprints.

3. **Team Structure Division:** At present, the entire project is divided into three main modules: ML/CV Model Sub-team, Full Stack Development Sub-team, and Data Management Sub-team. However, in order to improve execution efficiency and clarify responsibilities, we need to designate a team leader for each module. The team leader will be responsible for: 
   * Daily task coordination
   * Progress reporting
   * Problem recording and feedback

The team leader must report to the project manager in the weekly meeting, providing updates on the module’s progress, obstacles encountered, and necessary support.

4. **Unified Work Record Mechanism:** To address issues such as unclear progress tracking and delayed problem resolution, we have established a unified work recording system. All members must update task statuses in GitHub Issues in a timely manner, including:
   * Task name
   * Person in charge
   * Completion time
   * Execution status
   * Existing problems and solution process

Additionally, we will create a document specification template to ensure consistent formatting, making retrieval and review more efficient.