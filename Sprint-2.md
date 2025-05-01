## 1. Meeting Records of Sprint 2

### [week 7 meetings](https://github.com/spsaswat/plantdis/wiki/Week-7-Meetings-Summary)

### [week 8 meetings](https://github.com/spsaswat/plantdis/wiki/Week-8-Meetings-Summary)

### [week 9 meetings](https://github.com/spsaswat/plantdis/wiki/Week-9-Meetings-Summary)

## 2.1 Project Burndown Graph - Sprint 2:
![Burndown-Graph](https://github.com/user-attachments/assets/8c484e30-f473-4f1d-ac69-b8e7bd2c1c27)
## 2.2 Historical Sprint Velocity Data

| Sprint   | Plan Story Points | Complete Story Points | Completion Rate |
|----------|-------------------|------------------------|-----------------|
| Sprint 1 | 9                | 9                     | 100%            |
| Sprint 2 | 14                | 14                     | 100%            |

## 2.3 Sprint Velocity Trend
![image](https://github.com/user-attachments/assets/de80abfd-c63d-4edf-8a69-27f3ff1eeff8)

The average velocity for Sprint 1 and Sprint 2 is:
$(9 + 14) / 2 = 11.5$


## 3. Sprint 2 Review and Reflection
### 3.1. Sprint 2 Review Summary:
During the Sprint 2 Review, our mentor asked us to reflect on the communication dynamics between the team and the client. In the early stages of the project, communication was primarily conducted through formal regular meetings, usually led by the mentor or supervisor. As trust was established and the project progressed, we transitioned to more direct and informal communication methods. During the regular weekly meetings, we first held a full-team meeting to track overall project progress, followed by sub-team check-ins with the client. In addition to scheduled meetings, we also used a messaging platform (Microsoft Teams) to quickly clarify issues when needed.

Throughout Sprint 2, we encountered few communication challenges. However, when it became clear that we would not be able to meet some of the initial deadlines, we proactively explained the situation to the client in a timely manner. We provided clear reasons, such as unforeseen technical challenges and the need to maintain the quality of deliverables rather than rushing incomplete work. The client responded with understanding and appreciated the transparency and professionalism of our communication. We also added new issues as appropriate, and when a problem arose related to the model GPU required for data collection, we promptly visited the office to resolve it.

The tutor also encouraged us to reflect on how we could improve communication and delivery management. Looking back on this experience, we identified several areas for improvement. In future sprints, we aim to:

- Perform more thorough task breakdowns and complexity assessments before committing to deliverables.

- Include buffer time in proposed timelines to account for unforeseen challenges.

- Set clearer expectations with the client early on regarding the possibility of scope adjustments based on effort estimates.

Overall, the experience of Sprint 2 reinforced the importance of pragmatic planning, transparent communication, and proactive expectation management in maintaining effective client relationships.

---

### 3.2. Stakeholder Feedback and How It Was Addressed
The clients, Saswat and Ming, expressed a high level of satisfaction with the team's overall performance in Sprint-2, particularly praising the smooth and effective collaboration between various sub-teams. They noted that tasks were executed efficiently and delivered on time, with communication and coordination across team members being both timely and productive. They emphasized their appreciation for the team's strong sense of responsibility, cohesion, and adaptability, and expressed enthusiasm about continuing the partnership in future sprints.

However, Saswat specifically pointed out that while the UI/UX work had fallen slightly behind schedule last week, the full-stack development sub-team quickly identified the issue, adjusted their workflow, and managed to complete the tasks within the current sprint — a response he described as agile and commendable. Regarding the retrained detection model based on MobileNetV2, Saswat mentioned that the model now supports training and testing under different train/validation/test data splits. The machine learning sub-team adopted a new split of 70%/15%/15% instead of original 70%/20%/10% and successfully improved the model’s testing accuracy to 98.59%, surpassing the previous performance of 98.2%. This improvement reflects the team’s technical competence and iterative refinement mindset.

---
### 3.3. Sprint Retrospective
**What went well**<br>1.High Milestone Achievement Rates
: M1,M2,M3,M6 are completely finished.<br>2.Responsiveness to Challenges:
 The team quickly identified and addressed blockers such as the GPU detection issue on APPN equipment, ensuring technical problems were escalated and action plans were formed without significant delays.<br>3.Successful Demo Preparation and Delivery:
 Despite technical challenges, the team successfully prepared and presented demos to the client, showcasing tangible outcomes like the mobile UI, segmentation model, and detection model with high accuracy (98%).

**What didn’t**

- Version control issues: A pull request included over 5,000 unnecessary files due to an improperly configured `.gitignore`, causing confusion and delaying reviews.
- Code integration challenges: Merging branches from different sub-teams led to conflicts, slowing development and highlighting the need for better coordination.
- Client concerns over implementation pace: The client expressed dissatisfaction with the initial slow progress on Gemini integration and fine-tuning, though the team regained momentum and addressed these concerns effectively.

**Actions**

- In each meeting, review version control practices and task progress: Discuss issues with commits, pull requests, or implementation delays, and adjust guidelines or plans accordingly.
- Increase communication between sub-teams: Encourage members to share their current work focuses, branch statuses, and challenges to enhance mutual understanding and reduce integration issues.
- Provide timely support and clarifications: Address technical or client-related challenges promptly in meetings or through direct communication to maintain alignment and pace.


---
### 3.4. Adjustments For Next Sprint
Based on the execution and review of the current Sprint, where we completed mobile segmentation model testing, API integration, and optimization of the Q&A interface, our team conducted a comprehensive analysis and formulated the following adjustments and improvement strategies to guide the next Sprint:

1. **System Integration and Mobile Deployment Plan**:
As the next major goal is to integrate the segmentation and detection systems and deploy them on mobile platforms, we will set up a detailed integration and deployment plan. This plan will outline system interface definitions, model conversion workflows, performance benchmarks, and device compatibility requirements, ensuring smooth and efficient integration.

2. **Optimization of LLM-Based Analysis**:
To enhance the functionality of generating analysis results based on uploaded images, we will focus on optimizing the LLM (Large Language Model) interaction. Specific improvements include fine-tuning prompts, improving the relevance and interpretability of outputs, and implementing fallback mechanisms for uncertain cases.

3. **Mobile-Specific Testing Expansion**:
Building upon the initial mobile testing in the last Sprint, we will expand the testing scope to cover the newly integrated segmentation and detection functionalities. Comprehensive device testing, stress testing, and real-world usage simulations will be introduced to identify edge cases and optimize user experience.

4. **Automation of Image-to-Analysis Workflow**:
To streamline user interaction, we will design and implement an automatic pipeline where users can upload an image and directly receive system-generated analysis results. This pipeline will include automatic image preprocessing, result generation, and user-friendly output formatting.

5. **Continuous Documentation and Review Mechanism**:
To ensure sustainable development and efficient team collaboration, we will enhance the documentation process by introducing regular documentation review sessions. Each major feature or module update must be accompanied by corresponding technical documentation updates.