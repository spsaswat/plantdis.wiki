## Date
**Apr 29, 2025**

## Participants
**Srikanth Polisetty, Zezhou Wang, Runfeng Li, Yifan Jiang, Haoxiang Wang, Xiaoyu Li, Yuqian Zhang, Jinwen Wu, Saswat Panda (Client)**
## Goals
- Cross-check progress across sub-teams and prepare visual demos for tutor feedback  
- Present mobile UI, segmentation and detection model demos, and key results  
- Assign and track tasks and issues through GitHub  
- Reflect on and improve team-client communication strategies  
- Discuss technical progress (e.g., GPU issues, MobileNetV2 model improvement)

## Discussion Topics

| Time | Item | Presenter | Notes |
|------|------|-----------|-------|
| **Start of the Day Team Meeting (10:30–11:00)** | 1. Review sub-team deliverables and track progress<br>2. Finalize preparation for tutor demos<br>3. Identify blockers and assign quick resolution tasks | Team | - Sub-teams completed mobile UI, segmentation, and detection model components<br>- GPU detection problem on APPN machine blocked local data labeling; assigned urgent resolution task<br>- Prepared slides and interactive demos for tutor feedback session |
| **Tutor Meeting (12:30–14:00)** | 1. Present Sprint 2 results and visual demos<br>2. Discuss model accuracy improvements<br>3. Reflect on UI/UX delays and recovery<br>4. Receive tutor feedback on communication and delivery practices | Team & Tutor | - Showcased detection model retrained with 70/15/15 split, achieving 98.59% test accuracy (up from 98.2%)<br>- Tutor praised inter-subteam coordination and agility in addressing issues<br>- Full-stack team responded quickly to UI/UX backlog and completed deliverables on time<br>- Tutor emphasized continuing strong transparency and suggested refining delivery estimations in future sprints |
| **End of the Day Team Meeting (16:30–17:00)** | 1. Assign issues and sub-tasks based on Sprint retrospective<br>2. Review version control challenges<br>3. Plan integration and testing for next Sprint | Team | - Version control problems with large pull request due to `.gitignore` misconfig<br>- Code integration issues noted; better coordination needed<br>- Finalized next steps for model integration and mobile deployment |

## Action Items
- Resolve GPU detection issue on APPN equipment  
- Prepare mobile deployment plan and integration steps  
- Review Git versioning practices and prevent large PR errors  
- Improve coordination between sub-teams  
- Expand mobile testing coverage and automate image-to-analysis workflow  

## 3.2 Sprint Retrospective

**What went well**
1. **High Milestone Achievement Rates**: M1, M2, M3, and M6 are completely finished.  
2. **Responsiveness to Challenges**: The team quickly identified and addressed blockers such as the GPU detection issue on APPN equipment, ensuring technical problems were escalated and action plans were formed without significant delays.  
3. **Successful Demo Preparation and Delivery**: Despite technical challenges, the team successfully prepared and presented demos to the client, showcasing tangible outcomes like the mobile UI, segmentation model, and detection model with high accuracy (98%).

**What didn’t go well**
- **Version control issues**: A pull request included over 5,000 unnecessary files due to an improperly configured `.gitignore`, causing confusion and delaying reviews.  
- **Code integration challenges**: Merging branches from different sub-teams led to conflicts, slowing development and highlighting the need for better coordination.  
- **Client concerns over implementation pace**: The client expressed dissatisfaction with the initial slow progress on Gemini integration and fine-tuning, though the team regained momentum and addressed these concerns effectively.

**Actions**
- In each meeting, review version control practices and task progress: Discuss issues with commits, pull requests, or implementation delays, and adjust guidelines or plans accordingly.  
- Increase communication between sub-teams: Encourage members to share their current work focuses, branch statuses, and challenges to enhance mutual understanding and reduce integration issues.  
- Provide timely support and clarifications: Address technical or client-related challenges promptly in meetings or through direct communication to maintain alignment and pace.

## 3.3 Adjustments For Next Sprint

Based on the execution and review of the current Sprint, where we completed mobile segmentation model testing, API integration, and optimization of the Q&A interface, our team conducted a comprehensive analysis and formulated the following adjustments and improvement strategies to guide the next Sprint:

1. **System Integration and Mobile Deployment Plan**  
   As the next major goal is to integrate the segmentation and detection systems and deploy them on mobile platforms, we will set up a detailed integration and deployment plan. This plan will outline system interface definitions, model conversion workflows, performance benchmarks, and device compatibility requirements, ensuring smooth and efficient integration.

2. **Optimization of LLM-Based Analysis**  
   To enhance the functionality of generating analysis results based on uploaded images, we will focus on optimizing the LLM (Large Language Model) interaction. Specific improvements include fine-tuning prompts, improving the relevance and interpretability of outputs, and implementing fallback mechanisms for uncertain cases.

3. **Mobile-Specific Testing Expansion**  
   Building upon the initial mobile testing in the last Sprint, we will expand the testing scope to cover the newly integrated segmentation and detection functionalities. Comprehensive device testing, stress testing, and real-world usage simulations will be introduced to identify edge cases and optimize user experience.

4. **Automation of Image-to-Analysis Workflow**  
   To streamline user interaction, we will design and implement an automatic pipeline where users can upload an image and directly receive system-generated analysis results. This pipeline will include automatic image preprocessing, result generation, and user-friendly output formatting.

5. **Continuous Documentation and Review Mechanism**  
   To ensure sustainable development and efficient team collaboration, we will enhance the documentation process by introducing regular documentation review sessions. Each major feature or module update must be accompanied by corresponding technical documentation updates.
