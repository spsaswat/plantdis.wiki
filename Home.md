# TechLauncher-FLIR Wiki: PlantDis – A Plant Disease Detection Mobile App

Welcome to the ANU TechLauncher FLIR team wiki! This is the central documentation hub for **PlantDis**, a cross-platform mobile application for accurate plant disease detection using machine learning and computer vision.


## Table of contents

| Section | Contents |
|:--------|:---------|
| **Project Overview** | 1. [Project Introduction](#project-introduction)<br>2. [Project Vision](#project-vision)<br>3. [Technologies Overview](#technologies-overview)<br>4. [Team Members and Responsibilities](#team-members-and-responsibilities) |
| **Application Design** | 5. [Application Description](#application-description)<br>6. [Core Features](#core-features)<br>7. [User Stories, Personas, and Scenarios](#user-stories-personas-and-scenarios) <br> 8. [PlantDis Application User Manual](#PlantDis-Application-User-Manual) |
| **Planning & Execution** | 9. [Product Backlog](#product-backlog)<br> 10. [Consolidated Risk Log](#consolidated-risk-log) <br> 11.  [Milestone Timeline](#milestone-timeline)<br> 12. [Reflective and Execution](#reflective-and-execution)
| **Testing** | 13. [Test Report](#test-report)<br>
| **Sprint Retrospectives** | 14. [Sprints](#sprints) |
| **Meeting Minutes** | 15. [Meeting Records](#meeting-records) |
| **Future Plan** | 16. [Future Road Map](#Future-Road-Map) |


---

## Project Introduction
PlantDis is an innovative mobile application designed to accurately diagnose plant diseases through advanced machine learning and computer vision techniques. By capturing and analyzing images of plant leaves, users can quickly identify diseases and receive reliable, actionable recommendations. This application aims to empower farmers, gardeners, and agricultural researchers by providing swift and precise diagnostic results, thereby enhancing productivity and plant health management. PlantDis is proudly developed with support from the **Australian Plant Phenomics Network (APPN)** and benefits from the academic and research expertise provided by **The Australian National University (ANU)**.

## Project Vision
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


## Technologies Overview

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


## Team Members and Responsibilities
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


## Application Description

The PlantDis application is an innovative mobile tool designed to facilitate the rapid and convenient diagnosis of plant leaf health. Developed with the support of the Australian Plant Phenomics Network (APPN), this project builds upon the extensive expertise of the Plant Phenomics Group at the Australian National University (ANU). By utilizing advanced machine learning techniques, the app enables users to capture leaf images and receive immediate, accurate diagnostic results, providing valuable insights into the health status of plants.

Positioned at the forefront of plant phenomics, bioinformatics, and data visualization, the PlantDis application offers a cutting-edge approach to plant health assessment. It is designed to be a crucial tool for a variety of users, including farmers, agricultural laboratories, botanical research facilities, and educational institutions. This application will help users monitor plant health, identify issues early, and improve agricultural productivity by enabling better decision-making in crop management and research.

The PlantDis app aligns with the APPN's mission to support groundbreaking research in plant science and foster the development of open-source, high-throughput phenomics infrastructure. By contributing to the creation of open data sets, the application will support plant science researchers both nationally and internationally, advancing the field of plant phenomics and improving our understanding of plant health and agricultural systems.


<br> <hr>

## Core Features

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

## User Stories, Personas, and Scenarios
This section presents use stories, user personas, and practical scenarios to illustrate how our application can be effectively utilized in real-world contexts.
<br>
<br>
[User Stories](https://github.com/spsaswat/plantdis/wiki/User_Stories)

[Personas](https://github.com/spsaswat/plantdis/wiki/Personas)

[Scenarios](https://github.com/spsaswat/plantdis/wiki/Scenarios)

<br> <hr>

## PlantDis Application User Manual
Welcome to the PlantDis User Manual
Whether you're a farmer seeking quick crop disease diagnosis or a gardening enthusiast, PlantDis aims to be your pocket-sized smart plant doctor.

This manual guides you through getting started, detailing every step from taking photos to receiving professional AI recommendations. Here, you'll find:

* Quick Start: Explore all features on the main interface.
* Core Diagnosis: Learn how to get accurate disease analysis in just a few simple steps.
* Advanced Features: Explore how to chat with AI, adjust detection thresholds, and customize other settings.
* FAQ: Quickly find answers to your questions.
* Click the link below to read the full manual and begin your smart diagnosis journey!

➡️ [[Read the Full User Manual | User-Manual]](https://github.com/spsaswat/plantdis/wiki/PlantDis-Application-User-Manual)

<br> <hr>

## Product Backlog
Our [Product Backlog](https://github.com/users/spsaswat/projects/3) outlines all planned features, technical tasks, and user stories. It is maintained via GitHub Project Board with clearly prioritized items, story points, and progress tracking.

<br> <hr>

## Consolidated Risk Log
Our [Consolidated Risk Log](https://github.com/spsaswat/plantdis/wiki/Consolidated-Risk-Log) records the potential risks identified during the project development process, impact analysis, and corresponding response plans.

<br> <hr>

## Milestone Timeline
The [Milestones](https://github.com/spsaswat/plantdis/milestones) define major delivery targets across the project lifecycle. Each milestone reflects sprint goals and key deliverables, ensuring timely progress evaluation.

Milestone 1 – Data Annotation
→ [See detailed process here](https://github.com/spsaswat/plantdis/wiki/Data-Annotation-Process)

S1Milestone | Title | Status                                         
-- | -- | --                                                        
M1 | Data Annotation and Collection | ~100%                        
M2 | Detection Model | ~100%
M3 | Segmentation Model | ~100%
M4 | Flutter-Model Integration | ~100% 
M5 | UI/UX Design | ~100%
M6 | Flutter-Firebase Integration | ~100%

|S2 Milestone | Title | Status |
|-----------|-------|--------|
| M1 | Segmentation retraining | ~100% |
| M2 | Chain of Model training | ~100% |
| M3 | Model integration with flutter | ~100% |
| M4 | Website development | ~100% |
| M5 | Data labelling | ~100% |
 M6 | Testing | ~100% 

<br> <hr>

## Reflective and Execution
Our [Reflective and Execution](https://github.com/spsaswat/plantdis/wiki/Reflective-Execution) table is a project reflection log that tracks feedback, issues, improvement actions, and assigned responsibilities to ensure continuous project progress and quality.

<br> <hr>

## Test Report
This section will contain links to detailed test reports, such as the analysis of the background detection model and other components.

[Test Report: Background Detection Model](https://github.com/spsaswat/plantdis/wiki/Test-Report:-Background-Detection-Model)

[Test Report: Segmentation Detection Model](https://github.com/spsaswat/plantdis/wiki/Test-Report:-Segmentation-Detection-Model)

<br> <hr>

## Sprints 
This section contains sprint summaries, key accomplishments, blockers, and goals for each sprint phase.

[Sprint 1](https://github.com/spsaswat/plantdis/wiki/Sprint-1): Covers early planning, stakeholder engagement, and technical groundwork.

[Sprint 2](https://github.com/spsaswat/plantdis/wiki/Sprint-2): Completed the core app functionalities and trained the machine learning model, laying the groundwork for refinement and integration in Sprint 3

[Sprint 3](https://github.com/spsaswat/plantdis/wiki/Sprint-3): Optimized the core app functionalities and UI, added additional features, completed the "segmentation + detection" pipeline. Generated the usable APK and demo for the app.

[Sprint 4](https://github.com/spsaswat/plantdis/wiki/Sprint-4): Build the introduction website for the app, annotate image data, preprocess segmentation and detection datasets, and train the initial segmentation model. 

[Sprint 5](https://github.com/spsaswat/plantdis/wiki/Sprint-5): Continue image data annotation, test model performance, and retrain segmentation model based on evaluation results. 

[Sprint 6](https://github.com/spsaswat/plantdis/wiki/Sprint-6): Integrate the trained models with the Flutter app, continue training the detection model, evaluate performance, and provide feedback based on test results.

[Sprint Retrospective and Review Notes](https://github.com/spsaswat/plantdis/wiki/Sprint-Retrospective-and-Review-Notes): Sprint1-6 Summary
<br> <hr>

## Meeting Records
Meeting notes are documented weekly to capture key discussions, stakeholder feedback, and assigned actions. This ensures transparency, accountability, and alignment with project goals.

| S1 Records                                                                 | S2 Records                                                                 |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [S1 week 3 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-3-Meetings-Summary)   | [S2 week 1 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-1-Meetings-Summary)   |
| [S1 week 4 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-4-Meetings-Summary)   | [S2 week 2 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-2-Meetings-Summary)   |
| [S1 week 5 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-5-Meetings-Summary)   | [S2 week 3 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-3-Meetings-Summary)   |                                                                          
| [S1 week 6 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-6-Meetings-Summary)   | [S2 week 4 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-4-Meetings-Summary)   |
| [S1 week 7 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-7-Meetings-Summary)   | [S2 week 5 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-5-Meetings-Summary)   |
| [S1 week 8 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-8-Meetings-Summary)   | [S2 week 6 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-6-Meetings-Summary)   |
| [S1 week 9 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-9-Meetings-Summary)   | [S2 week 7 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-7-Meetings-Summary)   |                                                                           |
| [S1 week 10 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-10-Meetings-Summary) | [S2 week 8 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-8-Meetings-Summary)   |                                                                             |
| [S1 week 11 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-11-Meetings-Summary) | [S2 week 9 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-9-Meetings-Summary)                                                                           |
| [S1 week 12 meetings](https://github.com/spsaswat/plantdis/wiki/S1-Week-12-Meetings-Summary) | [S2 week 10 meetings](https://github.com/spsaswat/plantdis/wiki/S2-Week-10-Meetings-Summary)                                                                                         |

## Future Road Map
Our [Future Road Map](https://github.com/spsaswat/plantdis/wiki/Future-Road-Map) define the project's evolution path from the current demo version to a deployable, maintainable, and scalable product—establishing phase objectives, key milestones, task assignments, risk mitigation strategies, and quantitative metrics to guide delivery.



## 2026 S2 Documentation

Access all documentation for Semester 2, 2026 here:

[View 2026 S2 Documentation](2026-S2-Documentation)