# TechLauncher-FLIR Wiki: PlantDis – A Plant Disease Detection Mobile App

Welcome to the ANU TechLauncher FLIR team wiki! This is the central documentation hub for **PlantDis**, a cross-platform mobile application for accurate plant disease detection using machine learning and computer vision.


## Project Overview

1. [Project Introduction](#project-introduction)
2. [Project Vision](#project-vision)
3. [Technologies Overview](#technologies-overview)
4. [Team Members and Responsibilities](#team-members-and-responsibilities)

## Application Design

5. [Application Description](#application-description)
6. [Core Features](#core-features)
7. [User Stories, Personas, and Scenarios](#user-stories-personas-and-scenarios)

## Planning & Execution

8. [Product Backlog](#product-backlog)  
9. [Milestone Timeline](#milestone-timeline)  

##  Sprint Retrospectives

10. [Sprints](#sprints)

## Meeting Minutes

11. [Meeting Records](#meeting-records)

---
| # | Section | Contents |
|:-:|:--------|:---------|
| 1 | Project Overview | [Project Introduction](#project-introduction) |
| 2 | Project Overview | [Project Vision](#project-vision) |
| 3 | Project Overview | [Technologies Overview](#technologies-overview) |
| 4 | Project Overview | [Team Members and Responsibilities](#team-members-and-responsibilities) |
| 5 | Application Design | [Application Description](#application-description) |
| 6 | Application Design | [Core Features](#core-features) |
| 7 | Application Design | [User Stories, Personas, and Scenarios](#user-stories-personas-and-scenarios) |
| 8 | Planning & Execution | [Product Backlog](#product-backlog) |
| 9 | Planning & Execution | [Milestone Timeline](#milestone-timeline) |
|10 | Sprint Retrospectives | [Sprints](#sprints) |
|11 | Meeting Minutes | [Meeting Records](#meeting-records) |

---

## 1. Project Introduction
PlantDis is an innovative mobile application designed to accurately diagnose plant diseases through advanced machine learning and computer vision techniques. By capturing and analyzing images of plant leaves, users can quickly identify diseases and receive reliable, actionable recommendations. This application aims to empower farmers, gardeners, and agricultural researchers by providing swift and precise diagnostic results, thereby enhancing productivity and plant health management. PlantDis is proudly developed with support from the **Australian Plant Phenomics Network (APPN)** and benefits from the academic and research expertise provided by **The Australian National University (ANU)**.

## 2. Project Vision
_For_ farmers, gardeners, and agricultural researchers <br>
_Who_ need fast and accurate plant disease diagnosis to enhance crop health and productivity <br>
_The_ PlantDis _is a_ mobile application for plant disease identification <br>
_That_ provides swift and reliable diagnostics using machine learning and computer vision <br>
_Unlike_ traditional manual diagnosis or generic search engine methods <br>
_Our product_ offers image-based, scientifically validated results supported by leading research institutions like ANU and APPN <br>

<div style="text-align:left;">
  <p align="center">
     <img src="https://github.com/user-attachments/assets/76e65ed8-4b5c-4ca2-b8f0-af7785a38091" width="300" alt="APPN"/><br>
  </p>
  <p align="center">
  <img src="https://github.com/user-attachments/assets/98ba8ced-ec52-487a-98bd-069ed08ec991" width="300" alt="ANU"/>
  </p>
</div>
<br> <hr>


## 3. Technologies Overview

### 3.1 Segmentation, Detection Model and Transfer Learning
- **Pre-trained Segmentation Model**: Segment-Anything (SAM), Fast-SAM, Mask R-CNN (testing and training still in progress).
- **Pre-trained Detection Model Selection**: Evaluated EfficientNetB2, MobileNetV2, MobileNetV3Small, and MobileNetV3Large.
- **Final Choice**: **MobileNetV2** due to its **balance between accuracy (98%) and inference speed (0.0781s)**.
- **Model Training**:
  - Open-source datasets were preprocessed and fed into the MobileNetV2 model with pre-trained weights.
  - Fine-tuned using **custom layers**, **dropout**, and **batch normalization** to improve performance.

### 3.2 Flutter
- Cross-platform mobile development framework by Google.
- Utilized to create an intuitive UI for **image capture, disease diagnosis, and results visualization**.
- Provides **state management**, **widget-based UI components**, and **Firebase integration**.

### 3.3 Firebase
- **Authentication**: Secure user login and registration.
- **Firestore Database**: Stores user-specific **diagnosis results and feedback**.
- **Cloud Storage**: Saves images for **future analysis and model retraining**.

<br> <hr>


## 4. Team Members and Responsibilities
Role/Sub-team allocations for each team member:

| UID   |  Name  |   Role/Sub-team |
|:------|:------:|-------:|
| u7439262 | Zezhou Wang | ML/CV Model Sub-team | 
| u7751136 | Xiaoyu Li | ML/CV Model Sub-team |
| u7670021 | Haoxiang Wang | ML/CV Model Sub-team |
| u7837495 | Jinwen Wu | Full Stack Development Sub-team |
| u7808532 | Yifan Jiang | Full Stack Development Sub-team |
| u7142680 | Srikanth Polisetty | Full Stack Development Sub-team |
| u7562325 | Yuqian Zhang | Data Management Sub-team|
| u7749827 | Runfeng Li | Data Management Sub-team|

Key area(s) of responsibilities for each sub-team: <br>
**-- ML/CV Model Sub-team:** Selecting and training the core image segmentation and detection model for plant disease analysis; Testing the models' performance and integrate them in the mobile application. <br>
**-- Full Stack Development Sub-team:** Implementing secure authentication (Google Sign-In, guest access), integrating Firebase services for data storage and retrieval, connecting ML models with Flutter UI, developing responsive visualizations for disease detection results, implementing Gemini API integration for answering user queries about detected diseases, and ensuring robust security and offline functionality for rural areas. <br>
**-- Data Management Sub-team:** Manually annotating, labelling the plant leaf images, creating masks for the collected images for future use; Managing the Datasets.

<br> <hr>


## 5. Application Description

The PlantDis application is an innovative mobile tool designed to facilitate the rapid and convenient diagnosis of plant leaf health. Developed with the support of the Australian Plant Phenomics Network (APPN), this project builds upon the extensive expertise of the Plant Phenomics Group at the Australian National University (ANU). By utilizing advanced machine learning techniques, the app enables users to capture leaf images and receive immediate, accurate diagnostic results, providing valuable insights into the health status of plants.

Positioned at the forefront of plant phenomics, bioinformatics, and data visualization, the PlantDis application offers a cutting-edge approach to plant health assessment. It is designed to be a crucial tool for a variety of users, including farmers, agricultural laboratories, botanical research facilities, and educational institutions. This application will help users monitor plant health, identify issues early, and improve agricultural productivity by enabling better decision-making in crop management and research.

The PlantDis app aligns with the APPN's mission to support groundbreaking research in plant science and foster the development of open-source, high-throughput phenomics infrastructure. By contributing to the creation of open data sets, the application will support plant science researchers both nationally and internationally, advancing the field of plant phenomics and improving our understanding of plant health and agricultural systems.


<br> <hr>

## 6. Core Features

### 6.1 Login & Registration
- **Firebase Authentication** used for user sign-in and registration.
- Allows **guest access**.

### 6.2 Main Page
- Users **select plant type**, upload images via **camera or gallery**.
- Machine learning model **analyzes plant diseases**.
- Displays **real-time classification results**.

### 6.3 Result Page
- Displays **diagnosis result**, **confidence level**, and allows **feedback submission**.
- Users can **store results** in Firebase for future reference.

### 6.4 Settings Page
- **Dark Mode** for better user experience.
- **Text-to-Speech (TTS)** to **read out disease results aloud**.

<br> <hr>

## 7. User Stories, Personas, and Scenarios
This section presents use stories, user personas, and practical scenarios to illustrate how our application can be effectively utilized in real-world contexts.
<br>
<br>
[User Stories](https://github.com/spsaswat/plantdis/wiki/User_Stories)

[Personas](https://github.com/spsaswat/plantdis/wiki/Personas)

[Scenarios](https://github.com/spsaswat/plantdis/wiki/Scenarios)

<br> <hr>

## 8. Product Backlog
Our [Product Backlog](https://github.com/users/spsaswat/projects/3) outlines all planned features, technical tasks, and user stories. It is maintained via GitHub Project Board with clearly prioritized items, story points, and progress tracking.

<br> <hr>

## 9. Milestone Timeline
The [Milestones](https://github.com/spsaswat/plantdis/milestones) define major delivery targets across the project lifecycle. Each milestone reflects sprint goals and key deliverables, ensuring timely progress evaluation.

Milestone 1 – Data Annotation
→ [See detailed process here](https://github.com/spsaswat/plantdis/wiki/Data-Annotation-Process)

<br> <hr>

## 10. Sprints 
This section contains sprint summaries, key accomplishments, blockers, and goals for each sprint phase.

[Sprint 1](https://github.com/spsaswat/plantdis/wiki/Sprint-1): Covers early planning, stakeholder engagement, and technical groundwork.

[Sprint 2](https://github.com/spsaswat/plantdis/wiki/Sprint-2)

_→ Add links Sprint 3 once they are ready._

<br> <hr>

## 11. Meeting Records
Meeting notes are documented weekly to capture key discussions, stakeholder feedback, and assigned actions. This ensures transparency, accountability, and alignment with project goals.

[week 3 meetings](https://docs.google.com/document/d/1Vov19CUXsm4HVIbiS_1MgmH3hJE-PGuJ/edit?usp=share_link&ouid=103500761673592235004&rtpof=true&sd=true)

[week 4 meetings](https://docs.google.com/document/d/1iiNTCHGYrtTQGPoVVlmn9m8kUt5fiPaV/edit?usp=share_link&ouid=103500761673592235004&rtpof=true&sd=true)

[week 5 meetings](https://docs.google.com/document/d/1mcUJQRNXtVfuR12yoShdeVeoEe76KZY3/edit?usp=sharing&ouid=103500761673592235004&rtpof=true&sd=true)

[week 6 meetings](https://docs.google.com/document/d/1CKbkgsmLsJa2jA46DFC9GtOpnStnT6tO/edit?usp=sharing&ouid=103500761673592235004&rtpof=true&sd=true)

[week 7 meetings](https://docs.google.com/document/d/1lDorZ64sdyOiFM2GMYnyUAXW7dOK64LcrMK6ZDxmRtQ/edit?usp=sharing)

[week 8 meetings](https://docs.google.com/document/d/1N9dED7lpBKDFz9CoX-8Aj2cl-tjPhooF/edit?usp=sharing&ouid=103500761673592235004&rtpof=true&sd=true)

