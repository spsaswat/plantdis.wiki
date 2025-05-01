## Date
**Apr 29, 2025**

## Participants
**Srikanth Polisetty, Zezhou Wang, Runfeng Li, Yifan Jiang, Haoxiang Wang, Xiaoyu Li, Yuqian Zhang, Jinwen Wu, Saswat Panda (Client)**
## Goalshttps://github.com/spsaswat/plantdis/wiki/_new
- Cross-check progress across sub-teams and prepare visual demos for tutor feedback  
- Present mobile UI, segmentation and detection model demos, and key results  
- Assign and track tasks and issues through GitHub  
- Reflect on and improve team-client communication strategies  
- Discuss technical progress (e.g. MobileNetV2 model improvement)

## Discussion Topics

| Time | Item | Presenter | Notes |
|------|------|-----------|-------|
| **Start of the Day Team Meeting (10:30–11:00)** | 1. Review sub-team deliverables and track progress<br>2. Finalize preparation for tutor demos<br>3. Identify blockers and assign quick resolution tasks | Team | - Sub-teams completed mobile UI, segmentation, and detection model components<br>- Prepared  and interactive demos for sprint 2 |
| **Tutor Meeting (12:30–14:00)** | 1. Present Sprint 2 results and visual demos<br>2. Discuss model accuracy improvements<br>3. Reflect on UI/UX delays and recovery<br>4. Receive tutor feedback on communication and delivery practices | Team & Tutor | - Showcased detection model retrained with 70/15/15 split, achieving 98.59% test accuracy (up from 98.2%)<br>- Tutor praised inter-subteam coordination and agility in addressing issues<br>- Full-stack team responded quickly to UI/UX backlog and completed deliverables on time<br>- Tutor emphasized continuing strong transparency and suggested refining delivery estimations in future sprints |
| **End of the Day Team Meeting (16:30–17:00)** | 1. Assign issues and sub-tasks based on Sprint retrospective<br>2. Review version control challenges<br>3. Plan integration and testing for next Sprint | Team | - Version control problems with large pull request due to `.gitignore` misconfig<br>- Code integration issues noted; better coordination needed<br>- Finalized next steps for model integration and mobile deployment |

## Action Items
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

## Final Feedback Summary

The team successfully achieved key Sprint 2 milestones and delivered high-quality demos, including a detection model with 98% accuracy.  
We responded quickly to technical blockers like the GPU issue, ensuring minimal disruption to data workflows.  
However, version control errors and code integration conflicts caused delays and highlighted the need for better coordination.  
To improve, we will automate the image-to-analysis pipeline, expand mobile testing, and enhance LLM prompt quality.  
Going forward, we will also enforce consistent documentation and improve Git practices to support smoother collaboration.
