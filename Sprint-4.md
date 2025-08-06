## 1. Meeting Records of Sprint 4

### [week 1 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-1-Meetings-Summary)

### [week 2 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-2-Meetings-Summary)

### [week 3 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-3-Meetings-Summary)

## 2. Backlog, Team Items and Roadmap
### [sprint 4 backlog](https://github.com/users/spsaswat/projects/3/views/1?filterQuery=label%3ASPRINT-4)  
### [sprint 4 Team items](https://github.com/users/spsaswat/projects/3/views/3?filterQuery=label%3ASPRINT-4)  
### [sprint 4 roadmap](https://github.com/users/spsaswat/projects/3/views/4?filterQuery=label%3ASPRINT-4)

## 3. Issues In Sprint 4

| Issue Link                                                | Issue Title                                            | State      |
|-----------------------------------------------------------|--------------------------------------------------------|--------------------------------------------------------|
| [issue 76](https://github.com/spsaswat/plantdis/issues/76) | Create a Simple Introduction Website for Plant-dis        | In review |
| [issue 78](https://github.com/spsaswat/plantdis/issues/78) | Train segmentation model with prepared datasets         | Done |
| [issue 79](https://github.com/spsaswat/plantdis/issues/79) | Collect more segment dataset for training              | Done |
| [issue 81](https://github.com/spsaswat/plantdis/issues/81) | Prepare Plant Species Recognition Dataset              | Done |
| [issue 88](https://github.com/spsaswat/plantdis/issues/88) | Set up CI Pipeline with GitHub Actions                 | Done |
| [issue 89](https://github.com/spsaswat/plantdis/issues/89) | Design and Create Background for Hero Section Phone Mockup | Done |
| [issue 90](https://github.com/spsaswat/plantdis/issues/90) | Upgrade Google Sign-In to fix IOS building failed problem | Done |
| [issue 91](https://github.com/spsaswat/plantdis/issues/91) | Merge New and Existing Segmentation Datasets           | Done |
| [issue 92](https://github.com/spsaswat/plantdis/issues/92) | Sprint 4 Meetings Summary           | In progress |



## 4. Sprint 4 Review and Reflection
### 4.1. Sprint 4 Review Summary:
During the Sprint 4 review meeting, our team met with tutor to demonstrate the progress we had made and to receive further feedback. The meeting included a detailed demonstration of newly implemented features, a discussion of the challenges encountered, and our reflections on the sprint's outcomes.

**Key Activities:**

* We summarized the key achievements of Sprint 4, highlighting our response to previous feedback.
* The tutor reviewed the significant updates to the application, particularly the new user-centric features.
* We demonstrated:
    * A fully functional introductory website.
    * Improvements in model performance.
    * A fix for an issue on the iOS system.
    * The addition of a CI/CD (Continuous Integration/Continuous Deployment) pipeline.

**Individual Reflections:**

* Each team member presented their individual contributions, the challenges they faced, and their key learnings from Sprint 4.

**Tutor Feedback:**

The tutor commended the team's technical execution and offered several key recommendations to optimize your project management and development processes:

1.  **Establish a Systematic Requirements Documentation Process:** The tutor advised that you should not only listen to user communication and feedback but also document it systematically. This includes maintaining a clear stakeholder communication log and a user requirements document to ensure that all feature development has traceability. This means that every feature can be traced back to its original requirement source.

2.  **Decompose Large Topics into Smaller, Manageable Units:** The tutor emphasized the importance of decomposing large topics or features (Epics) into specific User Stories and technical Tasks. This iterative approach not only reduces development risk and makes issues easier to locate, but it also enables the team to deliver concrete, measurable value in each Sprint.

3.  **Optimize Work Planning and Respond to Unforeseen Situations:** The team mentioned that they had to work extra hours over the weekend due to online discussions with the client and making minor adjustments to the website. Regarding the team member's suggestion to "prepare backup plans for special situations," the tutor strongly agreed and considered it an excellent idea. At the same time, he added that the team should strive to schedule all project work within the designated project days to avoid using personal time and to ensure the project's sustainability.
---

### 4.2. Stakeholder Feedback and How It Was Addressed
During this phase, the client actively engaged with the team by asking about the overall website development process and provided relevant text content and documentation to support the creation of the web pages. Their input helped streamline the layout and ensure that the messaging aligned with their goals.

We also discussed logo options and general web aesthetics, including layout, color schemes, and typography. Based on this feedback, adjustments were made to improve visual coherence and user experience.

One specific request was to add a clickable button that, when triggered, would show a prompt message stating “This feature is not yet implemented.” This request was implemented to provide clear communication to users during staged development.

The client expressed high satisfaction with both the machine learning model and the website prototype, appreciating the team’s responsiveness and the clarity of the deliverables. This feedback reinforced our direction and ensured alignment with the client's expectations. Overall, the open and collaborative feedback loop significantly contributed to the success of the current development stage.

---
### 4.3. Sprint Retrospective
**4.3.1 What went well**
 - **On-time delivery, high efficiency**: Every committed task was finished on or before the target date. We maintained a smooth flow in our Kanban board, closed all sprint stories, and needed no spill-over to the next iteration.
 - **Noticeable model-performance gains**: After data augmentation and hyper-parameter tuning, the segmentation model improved by more than 5 pp, now exceeding 90 % IoU / accuracy. The newly-built leaf-species classifier (MobileNet V2 backbone) reached > 96 % accuracy on the test set.
 - **UI / UX upgrades to meet stakeholder feedback**: We updated the web frontend with clearer product descriptions, simplified navigation, and added numerous vivid images to illustrate the app. We also solved the web version. Client feedback was very positive.
 - **Strong team dynamics**: Our team collaborated well, communicated effectively, and maintained a positive atmosphere. This allowed us to overcome many challenges together.

**4.3.2 What didn’t**
 - **Overly Broad Issue Scopes**: Some issues were defined with themes that were too large or general, making them difficult to execute and track progress effectively.
 - **Lack of Documentation for Client Feedback**: Client feedback was not documented, which may cause some requests or suggestions might get forgotten or misunderstood later on.

**4.3.3 Actions**
 - **Break down large issues into smaller, manageable tasks**: When creating new issues, ensure each one has a clear, focused objective that can be completed and tracked within a sprint. Encourage team members to split big themes into actionable steps.

 - **Assign responsibility for documenting client feedback**: At each client meeting, designate a note-taker to promptly record all feedback, requests, and suggestions in a shared document or issue comment. This helps ensure nothing important gets lost or overlooked.
---
### 4.4. Adjustments For Next Sprint
- **Refine Issue Scope Definition**: Implement a more structured approach to issue scoping by breaking down broad themes into specific, measurable tasks with clear acceptance criteria. 
- **Strengthen Communication and Documentation Practices**: Enhance regular communication between team members and stakeholders through scheduled feedback sessions and follow-up meetings. Implement consistent documentation practices to record all client feedback, decisions, and action items in meeting notes and shared documents to ensure nothing gets forgotten or misunderstood.
- **Model Performance Testing and Optimization**: Conduct comprehensive testing of the current segmentation model and leaf-species classifier using diverse datasets to identify potential performance bottlenecks. Plan iterative model refinement sessions to optimize accuracy and efficiency based on real-world usage patterns and edge cases.
- **Stakeholder Communication Improvements**: Enhance schedule regular check-ins with stakeholders to ensure alignment and capture feedback in real-time, reducing the risk of miscommunication and ensuring all requirements are properly documented and addressed.