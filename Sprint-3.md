## 1. Meeting Records of Sprint 3

### [week 10 meetings](https://github.com/spsaswat/plantdis/wiki/Week-10-Meetings-Summary)

### [week 11 meetings](https://github.com/spsaswat/plantdis/wiki/Week-11-Meetings-Summary)

### [week 12 meetings](https://github.com/spsaswat/plantdis/wiki/Week-12-Meetings-Summary)


## 2.1 Project Burndown Graph - Sprint 3:
![Sprint3 Borndown](https://github.com/user-attachments/assets/9e3db1c7-f47d-481b-9ddc-4b45f1b93c52)


## 2.2 Historical Sprint Velocity Data

| Sprint   | Plan Story Points | Complete Story Points | Completion Rate |
|----------|-------------------|------------------------|-----------------|
| Sprint 1 | 9                | 9                     | 100%            |
| Sprint 2 | 14                | 14                     | 100%            |
| Sprint 3 | 14                | 14                     | 100%            |

### Why One Issue = One Story Point

We used a simple but efficient estimation approach where **each issue equals one story point**. This approach was chosen because:

- Issues were organised based on **certain topics and events**, which are roughly equal in complexity.
- It **reduced planning overhead**, allowing us to focus more on development and documentation.
- It made **velocity tracking simple and consistent**.

This estimation approach suited our team's size and sprint structure. For more complex projects, we would consider more granular estimation models.
## 2.3 Sprint Velocity Trend

![1](https://github.com/user-attachments/assets/9c1e3bf1-3d4b-4cfe-904f-5cf9416788a6)

### Sprint Velocity Analysis

Across the three sprints, the team demonstrated consistent and reliable delivery. The planned story points were 9, 14, and 14 respectively, with all sprints achieving a **100% completion rate**. This indicates strong alignment between planning and execution.

On average, the team completed **12.33 story points per sprint**, reflecting a stable and manageable workload. The increase from 9 story points in Sprint 1 to 14 in later sprints suggests improved team capacity and confidence over time.

The use of a one-issue-one-point estimation model provided a clear and efficient way to track progress. The consistent velocity and full completion across all sprints show that this estimation approach was effective for our project's scope and scale.

## 3. Sprint 3 Review and Reflection
### 3.1. Sprint 3 Review Summary:
During the Sprint 3 review session, our team met with tutor Sasha Pak to demonstrate progress and receive feedback. The session included a comprehensive walkthrough of our development outcomes, individual reflections, and suggestions for improvements.

#### Key Activities:
- We outlined the plan for this week. 
- The tutor reviewed the current state of our app. 
- We demonstrated:
  - Real-time plant disease classification and segmentation output
  - AI suggestion logic
  - Updated UI/UX features for displaying results and recommendations

#### Individual Reflections: 
- Each team member shared their contributions and challenges during Sprint 3.

#### Tutor Feedback: 
- The tutor expressed satisfaction with our steady progress and well-coordinated teamwork.
- One key recommendation was to implement a clear user guide on how to safely use AI model and the app, particularly addressing responsible AI usage and interpreting model outputs.

---

### 3.2. Stakeholder Feedback and How It Was Addressed
## Client Feedback (Saswat & Ming)
Feedback
Saswat and Ming were generally satisfied with the project’s progress and acknowledged that the current system is shaping up well. However, they provided the following suggestions:

The detection model still shows inaccuracies in some edge cases and needs further refinement to improve robustness.
The existing dataset is limited. They recommended that the data annotation sub-team schedule another session at the office to label more samples, particularly those the model currently struggles with.
They raised concerns about the vulnerability of password-based logins and suggested integrating Google OAuth to enhance account security and user convenience.
How It Was Addressed

The model team has begun analyzing failure cases and retraining the model with a focus on problematic examples.
A follow-up data annotation session was arranged to expand and diversify the training set.
Google OAuth was added to the development backlog, and initial investigation into Firebase Authentication integration is underway.
## Tutor Feedback (Sasha)
Feedback
Sasha reviewed each team member’s progress and emphasized the importance of data security. She echoed client concerns about login vulnerabilities and stressed the need to protect user data from potential attacks.

How It Was Addressed

The team discussed security risks and began drafting a checklist to guide secure development practices.
HTTPS was enforced across all endpoints, and OAuth login integration has been prioritized for future development.

---
### 3.3. Sprint Retrospective
**What went well**

- **TensorFlow.js Web Integration**: Successfully integrated TensorFlow.js for web-based plant disease detection, enabling cross-platform functionality
- **Segmentation-Detection Model Pipeline**: Established a robust pipeline for running both segmentation and detection models in sequence
- **Model Asset Management**: Properly organized and optimized model assets (model.json and bin files) for efficient loading and deployment
- **Positive Stakeholder Reception**: Received encouraging feedback on the implemented features and overall progress
- **Real-time Disease Classification**: Implemented functionality for real-time plant disease classification with visual feedback
- **Improved Pull Requests (PRs)**: The number of pull requests has increased compared to previous sprint, and the reviews are more thorough.

**What didn't**

- **Model Accuracy Limitations**: Current model accuracy requires improvement to meet production-level reliability
- **Technical Integration Challenges**:
  - Complexity in handling different model formats between web (TensorFlow.js) and mobile (TFLite)
  - Cross-platform compatibility issues requiring platform-specific code paths
- **Performance Optimization**: Model inference time needs further optimization for better user experience

**Actions**

- **Model Enhancement**:
  - Initiate comprehensive data annotation efforts for improved model accuracy
  - Research and implement architecture improvements for both segmentation and detection models
- **Performance Optimization**:
  - Optimize model loading and inference time for web platform
  - Implement model compression techniques to reduce size without sacrificing accuracy
- **Platform-specific Testing**:
  - Establish rigorous testing protocols for both web and mobile implementations
  - Create benchmark suite to measure and compare model performance across platforms

---
### 3.4. Adjustments For Next Sprint
In this sprint, we completed the integration of the segmentation and detection models and successfully deployed them on both the web and Android platforms; however, we also observed that the performance of both models remains below our expectations. Therefore, we have formulated the following adjustment strategies for the next sprint:

1. **Expanded Training Dataset and Model Retraining**: To address the accuracy shortcomings of both models, we will curate and integrate additional labeled data from diverse sources, including underrepresented leaf disease variants and varied lighting conditions. A comprehensive data augmentation pipeline (geometric transformations, color jitter, synthetic occlusions) will be implemented to further enrich the dataset. We will retrain both the segmentation and detection networks end-to-end using this expanded dataset, leveraging transfer learning and learning rate schedules to accelerate convergence and improve generalization.

2. **User Data Security Enhancements**: Regarding the user data security issues that may be caused by the Q&A function in the chat interface of the app calling a large model: In the next sprint, we can use end-to-end encryption (E2EE) and other methods to reduce the risk of server leakage or attacks by others. In addition, the firebase data security issue has been solved by hacking google locks, and there are no problems in this regard for the time being.