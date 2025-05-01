## Date
**Apr 29, 2025**

## Participants
**Srikanth Polisetty, Zezhou Wang, Runfeng Li, Yifan Jiang, Haoxiang Wang, Xiaoyu Li, Yuqian Zhang, Jinwen Wu, Saswat Panda (Client), Ming Dao (Client), Yash Srivastava (Client’s Coworker)**

## Goals
- Cross-check progress across sub-teams and prepare visual demos for tutor feedback  
- Present mobile UI, segmentation and detection model demos, and key results  
- Assign and track tasks and issues through GitHub  
- Reflect on and improve team-client communication strategies  
- Discuss technical progress (e.g., GPU issues, MobileNetV2 model improvement)

## Discussion Topics

| Time | Item | Presenter | Notes |
|------|------|-----------|-------|
| **Start of the Day Team Meeting (10:30–11:00)** | 1. Cross-check sub-team progress and demo readiness<br>2. Address technical issues with APPN equipment<br>3. Coordinate mobile platform preparation | Team | - Team aligned on current status and demo readiness<br>- APPN office equipment had GPU detection issues affecting data labeling, prompt action was taken to resolve this<br>- Mobile UI, segmentation, and detection model demos were finalized for review |
| **Tutor Meeting (12:30–14:00)** | 1. Sprint 2 Review with tutor<br>2. Reflect on team-client communication evolution<br>3. Identify communication improvements and technical progress<br>4. Discuss MobileNetV2 retraining and accuracy improvements | Team & Tutor | - Discussed shift from formal to informal communication via Teams<br>- Tutor emphasized the importance of proactive issue reporting and expectation setting<br>- Team shared actions taken on missed deadlines and GPU issues<br>- Reported improvement in detection model accuracy (98.59%) with revised data split (70/15/15) |
| **End of the Day Team Meeting (16:30–17:00)** | 1. Assign issues and sub-tasks based on Sprint retrospective<br>2. Review version control challenges<br>3. Plan integration and testing for next Sprint | Team | - Version control problems with large pull request due to `.gitignore` misconfig<br>- Code integration issues noted; better coordination needed<br>- Finalized next steps for model integration and mobile deployment |

## Action Items
- Resolve GPU detection issue on APPN equipment  
- Prepare mobile deployment plan and integration steps  
- Review Git versioning practices and prevent large PR errors  
- Improve coordination between sub-teams  
- Expand mobile testing coverage and automate image-to-analysis workflow  

## 3.1 Sprint 2 Review Summary
During the Sprint 2 Review, our mentor asked us to reflect on the communication dynamics between the team and the client. In the early stages of the project, communication was primarily conducted through formal regular meetings, usually led by the mentor or supervisor. As trust was established and the project progressed, we transitioned to more direct and informal communication methods. During the regular weekly meetings, we first held a full-team meeting to track overall project progress, followed by sub-team check-ins with the client. In addition to scheduled meetings, we also used a messaging platform (Microsoft Teams) to quickly clarify issues when needed.

Throughout Sprint 2, we encountered few communication challenges. However, when it became clear that we would not be able to meet some of the initial deadlines, we proactively explained the situation to the client in a timely manner. We provided clear reasons, such as unforeseen technical challenges and the need to maintain the quality of deliverables rather than rushing incomplete work. The client responded with understanding and appreciated the transparency and professionalism of our communication. We also added new issues as appropriate, and when a problem arose related to the model GPU required for data collection, we promptly visited the office to resolve it.

The tutor also encouraged us to reflect on how we could improve communication and delivery management. Looking back on this experience, we identified several areas for improvement. In future sprints, we aim to:

- Perform more thorough task breakdowns and complexity assessments before committing to deliverables.
- Include buffer time in proposed timelines to account for unforeseen challenges.
- Set clearer expectations with the client early on regarding the possibility of scope adjustments based on effort estimates.

Overall, the experience of Sprint 2 reinforced the importance of pragmatic planning, transparent communication, and proactive expectation management in maintaining effective client relationships.

## 3.2 Stakeholder Feedback and How It Was Addressed
The clients, Saswat and Ming, expressed a high level of satisfaction with the team's overall performance in Sprint 2, particularly praising the smooth and effective collaboration between various sub-teams. They noted that tasks
