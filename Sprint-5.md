# 1. Sprint Velocity
## Sprint 5 Burndown Graph
<img alt="屏幕截图 2025-08-27 120622" src="https://github.com/user-attachments/assets/7f6784c2-8f61-47a3-b25d-1b9ba1213f53" />


# 2. Risks
[Consolidated-Risk-Log](https://github.com/spsaswat/plantdis/wiki/Consolidated-Risk-Log)
| Category   | Risk                                                                 | Mitigation                                                                                   |
|------------|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| **Data**   | The datasets for different plants are imbalanced, leading to biased model performance (low recall for minority classes). | Apply data augmentation and weighted loss functions to balance class performance.             |
| **Technical** | Advanced backbones (e.g., MobileNetV3-Large, EfficientNet-Lite0) may not improve performance. | Adjust training strategies (learning rate, batch size) and compare results with baseline models. |
|            | Quantization and lightweight deployment could cause accuracy loss on mobile devices. | Test multiple quantization methods (e.g., INT8, mixed precision) and evaluate trade-offs.     |
| **Progress**  | Hyperparameter tuning may take longer than expected, delaying model integration and testing. | Use automated tuning methods (grid search, Bayesian optimization) and prioritize key parameters. |
|            | GPU resources may be insufficient when training multiple models simultaneously. | Schedule training tasks in batches and optimize code for faster convergence.                  |


# 3. Tasks
 - **Haoxiang Wang:** During Sprint 5, I successfully trained disease detection models for corn, pepper, and grape, completing their respective training pipelines with MobileNet V2 as the backbone and validating performance on the dedicated datasets ([issue 105](https://github.com/spsaswat/plantdis/issues/105) and [issue 104](https://github.com/spsaswat/plantdis/issues/104)). In addition, I experimented with more advanced backbones to improve the accuracy and robustness of our plant classification models, which provided insights into potential directions for future optimization ([issue 108](https://github.com/spsaswat/plantdis/issues/108)).

- **Runfeng Li**: During Sprint 5, my main contributions were concentrated in three areas: project documentation improvement, front-end web page optimization, and key model testing. 1. Documentation: (1) Created [Consolidated Risk Log](https://github.com/spsaswat/plantdis/wiki/Consolidated-Risk-Log) of the project. (2) Completed  [Reflective Execution](https://github.com/spsaswat/plantdis/wiki/Reflective-Execution) documentation in collaboration with Yuqian. 2. Web Optimization: According to customer requirements, the illustrations of all core functions of the official website have been updated([Issue #111](https://github.com/spsaswat/plantdis/issues/111)). For the final effect, please visit: [plantdis.github.io](https://plantdis.github.io/). 3. Model Testing: Completed testing of the background detection model ([Issue #107](https://github.com/spsaswat/plantdis/issues/107)) And wrote a detailed [Test Report: Background Detection Model](https://github.com/spsaswat/plantdis/wiki/Test-Report:-Background-Detection-Model)。

- **Jinwen Wu**: I solved two main issues during Sprint 5. First, I [integrated the new background detection and leaf segmentation models](https://github.com/spsaswat/plantdis/issues/102) into our Flutter application. This involved several full-stack development tasks. Second, I revised the [AI suggestion logic for "healthy" results](https://github.com/spsaswat/plantdis/issues/110). The original system simply prompt “xx_healthy” to the ai model for suggestion, now it will correctly respond to the corresponding results.

- **Yuqian Zhang**: During Sprint 5, I conduct (1) Record the meeting then documented (2) Completed  [Reflective Execution](https://github.com/spsaswat/plantdis/wiki/Reflective-Execution) documentation (3) Done [Segmentation Detection Module](https://github.com/spsaswat/plantdis/wiki/Test-Report:-Segmentation-Detection-Model)

- **Xiaoyu Li:** Trained and validated **plant disease classification** models for **potato, tomato, and apple**, completing their respective training pipelines with MobileNet V2, standardized evaluation (confusion matrix & classification report), and exported **TFLite** for mobile deployment ([issue 103](https://github.com/spsaswat/plantdis/issues/103) and [issue 105](https://github.com/spsaswat/plantdis/issues/105)). Also completed a **leaf species classification** model with the same pipeline and export workflow to support on-device testing ([issue 83](https://github.com/spsaswat/plantdis/issues/83)).

- **Yifan Jiang**: During Sprint 5, I established a comprehensive unit testing foundation for the Flutter plant disease detection application, completing several test files covering core data models and utility classes with proper mock implementations and edge case validation ([issue 112](https://github.com/spsaswat/plantdis/issues/112)). Additionally, I started UI tests for key UI components including plant list views, camera capture functionality, and analysis result displays, providing solid test coverage for the application's user interface layer ([issue 114](https://github.com/spsaswat/plantdis/issues/114)).


# 4. Sprint 5 Review and Reflection
### 4.1. Sprint 5 Review Summary:
#### **4.1.1. Sprint 5 Accomplishments Review**
The meeting began with each team member presenting their individual contributions during Sprint 5. The core tasks for the sprint were successfully completed, with significant progress made in documentation, web optimization, and model testing.

#### **4.1.2. Current Blockers and Challenges**
During the review, the team identified a critical blocker that requires urgent communication with the client:

* **UI and Format Conflict in the AI Suggestion Feature:**
    * **UI Display Issue:** Recent UI modifications made by the client for the "AI Suggestion" section have caused a visibility problem in **light mode**, where the text color is white, rendering it unreadable against the light background.
    * **Content Format Mismatch:** The new UI applies **Markdown styling** to render the text. However, our backend prompt is currently configured to output **plain text** only. This creates a conflict between the generated output and the front-end rendering.

    **Next Steps:** An immediate follow-up with the client is required to confirm whether the "AI Suggestion" text should be plain text or Markdown, allowing us to make the necessary technical adjustments.


#### **4.1.3. Process Improvement Suggestions**
Based on the experiences from this sprint, the team proposed the following process improvements:

* **Optimize the Risk Log:**
    1.  **Clarify Ownership:** Add a `Responsibility` column to the risk log to assign a clear owner to each risk.
    2.  **Track Risk Status:** Add a status column (e.g., `Solved` or `Not Solved`) to more intuitively track the lifecycle of each risk.


#### **4.1.4. Sprint 6 Preliminary Plan & Potential Obstacles**
The team discussed the initial outlook for Sprint 6 and identified a primary potential challenge:

* **Main Challenge:** Achieving a sufficiently high **test coverage** for the entire application. As feature integration increases, comprehensive testing will be critical to ensuring product quality and will be a key focus for Sprint 6 planning.


#### **4.1.5. Team Self-Assessment**
The team conducted a self-assessment of its performance across several dimensions:

* **Planning and Organization:**
    * **Strengths:** The team has a very clear and shared understanding of the overall project goals and direction.
    * **Areas for Improvement:** There is a need for more detailed task planning, specifically to "create more detailed plans for smaller parts" by breaking down high-level objectives into more granular, executable sub-tasks.

* **Execution and Collaboration:**
    * **Areas for Improvement:** Communication between sub-teams should be more frequent to enhance synergy, resolve dependencies faster, and ensure alignment.

---

### 4.2. Stakeholder Feedback and How It Was Addressed

The client mentioned that there will be another meeting to further optimize the website. They acknowledged that the pipeline issue has already been resolved and expressed overall satisfaction with the progress.


---
### 4.3. Sprint Retrospective
**4.3.1 What went well**
- **On-time delivery.** We met our sprint goals on schedule. Tasks were broken down clearly and tracked closely, which kept the team focused and reduced last-minute risk.

- **Strong model performance.** The models trained this sprint achieved high accuracy and stable validation results. They are ready for practical use and for TFLite deployment.

- **CI/CD added.** We set up a basic CI/CD pipeline for training and export. It now runs key checks automatically and produces consistent artifacts, which saves time and prevents regressions.

- **Comprehensive testing and fast feedback.** We tested the models thoroughly (confusion matrix, classification report, and test set evaluation). Results were shared quickly in the channel, and we acted on feedback within the same day.

- **Successful integration.** We integrated the background-check module and the segmentation model into the pipeline. The components now work together smoothly and support later feature work.

- **Team coordination.** Handoffs were clear, PRs were reviewed in a timely manner, and documentation was updated alongside code. This improved speed and reduced rework.

**4.3.2 What didn’t**
- **Delayed communication.** Team communication was sometimes not timely, with online replies occasionally taking half a day, which slowed down decision-making and task progress.

**4.3.3 Actions**
- **Enhance communication.** Use weekly in-person meetings to actively clarify responsibilities and align on tasks, reducing the need for long online discussions. At the same time, check Teams regularly to avoid missing messages and keep replies timely.
---
### 4.4. Adjustments For Next Sprint
**Resolve UI and Format Conflicts in AI Suggestion Feature**: Address the display issues in light mode where text becomes unreadable, and fix the mismatch between Markdown rendering on the frontend and plain text output from the backend. Confirm with the client whether the final output should be plain text or Markdown to ensure consistent rendering.

**Optimize Risk Log Management**: Improve the risk tracking process by adding a clear responsibility column to assign ownership for each risk, and introducing a status column (e.g., Solved / Not Solved) to provide better visibility into the lifecycle of identified risks.

**Enhance Cross-Team Communication**: Strengthen collaboration between different groups to improve interaction models with the app. Establish regular knowledge-sharing sessions and progress syncs to reduce miscommunication, align priorities, and accelerate issue resolution efficiency.