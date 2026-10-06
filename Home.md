
# TechLauncher-FLIR Wiki: PlantDis – A Plant Disease Detection App

Welcome to the ANU TechLauncher FLIR team wiki! This is the central documentation hub for **PlantDis**, a cross-platform application for plant disease detection using machine learning and computer vision. The project has been developed by two consecutive student cohorts:

| Cohort | Period | Focus |
|:-------|:-------|:------|
| **2025 team** | 2025 S1 – S2 | Built the original mobile app, trained the segmentation + detection models, built the introduction website, annotated the first datasets |
| **2026 team** | 2026 S1 – S2 | Took over the codebase; added local guest mode and multi-platform support, drone-image workflows (manual and SAM-based segmentation, batch processing), CI, and the minimum-information README |

This page describes the project as it stands now and tracks the 2026 team's work. The 2025 team's milestones, sprints, meeting records and team list are kept on the [2025 Archive](https://github.com/spsaswat/plantdis/wiki/2025-Archive) page.


## Table of contents

| Section | Contents |
|:--------|:---------|
| **Project Overview** | 1. [Project Introduction](#project-introduction)<br>2. [Project Vision](#project-vision)<br>3. [Technologies Overview](#technologies-overview)<br>4. [Team Members](#team-members) |
| **Application Design** | 5. [Application Description](#application-description)<br>6. [Core Features](#core-features)<br>7. [User Stories, Personas, and Scenarios](#user-stories-personas-and-scenarios)<br>8. [PlantDis Application User Manual](#plantdis-application-user-manual) |
| **Planning & Execution** | 9. [Product Backlog](#product-backlog)<br>10. [Consolidated Risk Log](#consolidated-risk-log)<br>11. [Milestone Timeline](#milestone-timeline)<br>12. [Reflective and Execution](#reflective-and-execution) |
| **Testing & CI** | 13. [Test Report](#test-report)<br>14. [CI/CD](#cicd) |
| **Sprints** | 15. [Sprints](#sprints) |
| **Meeting Minutes** | 16. [Meeting Records](#meeting-records) |
| **Future Plan** | 17. [Future Road Map](#future-road-map) |


---

## Project Introduction
PlantDis is an application that diagnoses plant diseases from images using machine learning and computer vision. Users capture or select images of plant leaves, quickly identify diseases and receive actionable guidance. Since 2026 it also supports **drone images**: individual leaves in an aerial image are segmented and analysed as one batch. PlantDis aims to help farmers, gardeners, and agricultural researchers improve productivity and plant health management. PlantDis is developed with support from the **Australian Plant Phenomics Network (APPN)** and the academic and research expertise of **The Australian National University (ANU)**.

> PlantDis is a research and teaching project. Its predictions are not a substitute for diagnosis by a plant pathologist or agronomist.

## Project Vision
_For_ farmers, gardeners, and agricultural researchers <br>
_Who_ need fast and accurate plant disease diagnosis to enhance crop health and productivity <br>
_The_ PlantDis _is a_ plant disease identification application <br>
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

**Current (2026)**
- **Species classifier**: recognises 14 plant labels (apple, blueberry, cherry, corn, grape, orange, peach, pepper, potato, raspberry, soybean, squash, strawberry, tomato).
- **Disease classifiers**: dedicated species-specific models bundled for apple, corn, grape, pepper, potato and tomato. Other recognised species fall back to a generic inference path.
- **Leaf segmentation**: ONNX (default) or TensorFlow Lite segmentation models.
- **Drone workflow**: leaves are outlined with a brush-based manual mask editor, or imported from masks generated with **Segment Anything (SAM)** as a NumPy `.npy` file and corrected in the same editor. SAM runs outside the app.
- **Known limitation**: the automatic segmentation still relies on a test model; a drone-specific Mask R-CNN model has not been trained yet.

**Earlier work (2025)**
- Pre-trained segmentation models evaluated: Segment-Anything (SAM), Fast-SAM, Mask R-CNN.
- Detection models evaluated: EfficientNetB2, MobileNetV2, MobileNetV3Small, MobileNetV3Large.
- Final choice at that time: **MobileNetV2**, balancing accuracy (98%) and inference speed (0.0781s).
- Training: open-source datasets, pre-trained weights, fine-tuned with custom layers, dropout and batch normalization.

### 3.2 Flutter
- Cross-platform framework by Google; the current app lives in `ui_dev/flutter_test_application_1`.
- Projects exist for Android, iOS, macOS, Windows, Linux and Web. CI builds Android, iOS, Windows, macOS and Linux (debug); treat other targets as development targets until verified in a release process.
- Provides the UI for image capture, diagnosis, mask editing, batch results and settings.

### 3.3 Firebase and local storage
- **Authentication, Firestore, Cloud Storage** for the cloud mode (user data, diagnosis results, images for future retraining).
- **Local guest mode (2026)**: images and records are stored on the device without an account.

### 3.4 AI suggestions
- Optional care suggestions and chat through **Gemini** or **OpenRouter** when API keys are supplied. Classification does not depend on these keys.
- The Gemini model has been moved to `gemini-flash-latest` after earlier models were retired.

<br> <hr>


## Team Members

2026 team (S1 – S2). The 2025 team is listed on the [2025 Archive](https://github.com/spsaswat/plantdis/wiki/2025-Archive) page.

| UID | Name |
|:----|:-----|
| u8023121 | Hanxiao Ma |
| u7802578 | Yubin Zhan |
| u8204430 | Mukul Sharma |
| u7627363 | Zongjing Han |

<br> <hr>


## Application Description

The PlantDis application is a tool for rapid and convenient diagnosis of plant leaf health. Developed with the support of the Australian Plant Phenomics Network (APPN), this project builds upon the expertise of the Plant Phenomics Group at the Australian National University (ANU). Using machine learning, the app enables users to capture leaf images and receive diagnostic results, providing insight into the health status of plants.

Positioned at the intersection of plant phenomics, bioinformatics, and data visualization, PlantDis is designed for farmers, agricultural laboratories, botanical research facilities, and educational institutions. It helps users monitor plant health, identify issues early, and make better decisions in crop management and research.

The app aligns with the APPN's mission to support plant science research and the development of open-source, high-throughput phenomics infrastructure. By contributing to open data sets, it supports plant science researchers nationally and internationally.

<br> <hr>

## Core Features

### 6.1 Login, Registration and Guest Mode
- **Firebase Authentication** for sign-in and registration (cloud mode).
- **Local guest mode (2026)**: no account needed; data is stored on the device. On platforms that support it, a **Save data on cloud** switch on the welcome screen controls whether guest data goes to Firebase or stays local; Linux always uses local guest mode.

### 6.2 Single-Leaf Analysis
- Select an image from the gallery, or capture one on platforms with a camera.
- Species is detected first, then the species-specific disease model runs.
- Results show species, disease class, confidence levels, segmented image, and an optional AI care suggestion; users can add notes and store results.

### 6.3 Drone Image Batch Processing (2026, desktop)
- Drone images are recognised by filename and EXIF metadata.
- **Manual segmentation**: paint one mask per leaf (Pen, Erase, Add mask, Delete selected, Undo) with illustrated in-app help.
- **Automatic segmentation**: import SAM masks from a `.npy` file, review and correct them with the same editor.
- Each leaf is analysed through the existing pipeline with progress tracking (completed / failed / cancelled / partial batches).
- Batch result page: species counts, disease counts, healthy/diseased totals, dominant disease, average confidence, and a link to each leaf's own result.

### 6.4 AI Suggestions and Chat
- Optional follow-up suggestions via Gemini or OpenRouter (API keys required).

### 6.5 Settings
- **Dark Mode**, **Segmentation Confidence Threshold**, and **Default Segmentation Model** (ONNX or TFLite); see the user manual.

<br> <hr>

## User Stories, Personas, and Scenarios
This section presents user stories, user personas, and practical scenarios to illustrate how our application can be used in real-world contexts. The user stories page is the maintained version and includes the 2026 drone and batch-processing stories.

[User Stories](https://github.com/spsaswat/plantdis/wiki/User_Stories)

[Personas](https://github.com/spsaswat/plantdis/wiki/Personas)

[Scenarios](https://github.com/spsaswat/plantdis/wiki/Scenarios)

<br> <hr>

## PlantDis Application User Manual
The manual covers getting started (including local guest mode), single-leaf diagnosis, the drone-image batch workflow with the mask editor, AI chat, settings, and an FAQ.

➡️ [Read the Full User Manual](https://github.com/spsaswat/plantdis/wiki/PlantDis-Application-User-Manual)

<br> <hr>

## Product Backlog
Our [Product Backlog](https://github.com/users/spsaswat/projects/3) outlines all planned features, technical tasks, and user stories. It is maintained via GitHub Project Board with prioritised items, story points, and progress tracking. Per-sprint PBIs for 2026 are linked from the [Sprints](#sprints) section.

<br> <hr>

## Consolidated Risk Log
Our [Consolidated Risk Log](https://github.com/spsaswat/plantdis/wiki/Consolidated-Risk-Log) records potential risks identified during development, impact analysis, and response plans. It contains the 2025 risks and, since 2026, a separate section for risks raised by the 2026 team.

<br> <hr>

## Milestone Timeline
The [Milestones](https://github.com/spsaswat/plantdis/milestones) define major delivery targets. Each milestone reflects sprint goals and key deliverables.

| Semester | Milestone | Title | Status |
|:--|:--|:--|:--|
| 2026 S1 | M1 | Project setup and Testing | [100% Complete](https://github.com/spsaswat/plantdis/milestone/13) |
| 2026 S1 | M2 | Localization storage for guest | [100% Complete](https://github.com/spsaswat/plantdis/milestone/14) |
| 2026 S1 | M3 | Desktop Model Update and bugfix | [100% Complete](https://github.com/spsaswat/plantdis/milestone/16) |
| 2026 S1 | M4 | MobileApp feature optimise | [100% Complete](https://github.com/spsaswat/plantdis/milestone/17) |
| 2026 S1 | M5 | Data Labeling | [100% Complete](https://github.com/spsaswat/plantdis/milestone/18) |
| 2026 S1 | M6 | Feature optimised | [100% Complete](https://github.com/spsaswat/plantdis/milestone/19) |
| 2026 S2 | M7 | Manual Segmentation page and Data Labeling | [100% Complete](https://github.com/spsaswat/plantdis/milestone/20) |
| 2026 S2 | M8 | Dataset prepare, drone masks segmentation and mask editor | [100% Complete](https://github.com/spsaswat/plantdis/milestone/21) |
| 2026 S2 | M9 | Integrate new model & delivery prepare | [75% Complete (6/8)](https://github.com/spsaswat/plantdis/milestone/22) |

The 2025 milestones are on the [2025 Archive](https://github.com/spsaswat/plantdis/wiki/2025-Archive) page.

<br> <hr>

## Reflective and Execution
Our [Reflective and Execution](https://github.com/spsaswat/plantdis/wiki/Reflective-Execution) table is a project reflection log that tracks feedback, issues, improvement actions, and assigned responsibilities.

<br> <hr>

## Test Report
Detailed test reports (written by the 2025 team):

[Test Report: Background Detection Model](https://github.com/spsaswat/plantdis/wiki/Test-Report:-Background-Detection-Model)

[Test Report: Segmentation Detection Model](https://github.com/spsaswat/plantdis/wiki/Test-Report:-Segmentation-Detection-Model)

Test planning and cases: [Test Plan](https://github.com/spsaswat/plantdis/wiki/PlantDis-Test-Plan) · [Test Case Document](https://github.com/spsaswat/plantdis/wiki/Test-Case-Document)

## CI/CD
Since 2026, the Flutter CI workflow runs tests and `flutter analyze` on every relevant change, builds an Android debug APK, and runs debug build checks for iOS, Windows, macOS and Linux. See [PlantDis CI/CD](https://github.com/spsaswat/plantdis/wiki/PlantDis-CI-CD).

<br> <hr>

## Sprints
Sprint summaries, key accomplishments, blockers, and goals for the 2026 team. The 2025 sprints are on the [2025 Archive](https://github.com/spsaswat/plantdis/wiki/2025-Archive) page.

**2026 S1**

- [Sprint 1](https://github.com/spsaswat/plantdis/wiki/2026-Sprint1-Goal): set up the project, tested the app on every platform, fixed macOS and iOS problems, and found the Windows upload and Linux Firebase problems that led to the local-first direction. ([Goal](https://github.com/spsaswat/plantdis/wiki/2026-Sprint1-Goal) · [PBIs](<https://github.com/spsaswat/plantdis/wiki/2026-Sprint1-Product-Backlog-Items-(PBIs)>) · [Review](https://github.com/spsaswat/plantdis/wiki/2026-Sprint1-Review) · [Retrospective](https://github.com/spsaswat/plantdis/wiki/2026-Sprint1-Retrospective))
- [Sprint 2](https://github.com/spsaswat/plantdis/wiki/2026-Sprint2-Goal): made guest mode work locally without Firebase, fixed model loading and AI suggestion problems, and added the "Save data on cloud" switch. ([Goal](https://github.com/spsaswat/plantdis/wiki/2026-Sprint2-Goal) · [PBIs](<https://github.com/spsaswat/plantdis/wiki/2026-Sprint2-Product-Backlog-Items-(PBIs)>) · [Review](https://github.com/spsaswat/plantdis/wiki/2026-Sprint2-Review) · [Retrospective](https://github.com/spsaswat/plantdis/wiki/2026-Sprint2-Retrospective))
- [Sprint 3](https://github.com/spsaswat/plantdis/wiki/2026-Sprint3-Goal): allocated leaf images for labelling and added the drone-image picker on desktop. ([Goal](https://github.com/spsaswat/plantdis/wiki/2026-Sprint3-Goal) · [PBIs](<https://github.com/spsaswat/plantdis/wiki/2026-Sprint3-Product-Backlog-Items-(PBIs)>) · [Review](https://github.com/spsaswat/plantdis/wiki/2026-Sprint3-Review) · [Retrospective](https://github.com/spsaswat/plantdis/wiki/2026-Sprint3-Retrospective))

**2026 S2**

- [Sprint 4](https://github.com/spsaswat/plantdis/wiki/2026-Sprint4-Goal): reviewed the project, continued data labelling, and agreed a client-approved workflow and task breakdown for drone-image batch processing (Issue #148). ([Goal](https://github.com/spsaswat/plantdis/wiki/2026-Sprint4-Goal) · [PBIs](<https://github.com/spsaswat/plantdis/wiki/2026-Sprint4-Product-Backlog-Items-(PBIs)>) · [Review](https://github.com/spsaswat/plantdis/wiki/2026-Sprint4-Review) · [Retrospective](https://github.com/spsaswat/plantdis/wiki/2026-Sprint4-Retrospective))
- [Sprint 5](https://github.com/spsaswat/plantdis/wiki/2026S2-Sprint5-Goal): implemented and validated automatic leaf segmentation with brush/eraser correction and `.npy` mask import; continued labelling; client approved moving to brush-based outline annotation. ([Goal](https://github.com/spsaswat/plantdis/wiki/2026S2-Sprint5-Goal) · [PBIs](<https://github.com/spsaswat/plantdis/wiki/2026-Sprint5-Product-Backlog-Items-(PBIs)>) · [Review](https://github.com/spsaswat/plantdis/wiki/2026-Sprint5-Review) · [Retrospective](https://github.com/spsaswat/plantdis/wiki/2026-Sprint5-Retrospective))
- [Sprint 6](https://github.com/spsaswat/plantdis/wiki/2026-Sprint6-Goal): added in-editor help for mask editing, set up multi-platform CI/CD with tests, sped up batch processing, and aligned the README; integration of the updated model is waiting for the client. ([Goal](https://github.com/spsaswat/plantdis/wiki/2026-Sprint6-Goal) · [PBIs](<https://github.com/spsaswat/plantdis/wiki/2026-Sprint6-Product-Backlog-Items-(PBIs)>) · [Review](https://github.com/spsaswat/plantdis/wiki/2026-Sprint6-Review) · [Retrospective](https://github.com/spsaswat/plantdis/wiki/2026-Sprint6-Retrospective))

<br> <hr>

## Meeting Records
Meeting notes are documented weekly to capture key discussions, stakeholder feedback, and assigned actions.

| S1 2026 | S2 2026 |
|---|---|
| [Week 4](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK4-Client-Meeting-Minutes) | [Week 1](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-1-Client-Meeting-Minutes) |
| [Week 5](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK5-Client-Meeting-Minutes) | [Week 2](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-2-Client-Meeting-Minutes) |
| [Week 6](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK6-Client-Meeting-Minutes) | [Week 3](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-3-Client-Meeting-Minutes) |
| [Week 7](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK7-Client-Meeting-Minutes) | [Week 4](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-4-Client-Meeting-Minutes) |
| [Week 8](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK8-Client-Meeting-Minutes) | [Week 5](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-5-Client-Meeting-Minutes) |
| [Week 9](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK9-Client-Meeting-Minutes) | [Week 6](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-6-Client-Meeting-Minutes) |
| [Week 10](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK10-Client-Meeting-Minutes) | [Week 7](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-7-Client-Meeting-Minutes) |
| [Week 11](https://github.com/spsaswat/plantdis/wiki/2026S1-WEEK11-Client-Meeting-Minutes) | [Week 8](https://github.com/spsaswat/plantdis/wiki/2026S2-Week-8-Client-Meeting-Minutes) |

The 2025 meeting records are on the [2025 Archive](https://github.com/spsaswat/plantdis/wiki/2025-Archive) page.

<br> <hr>

## Future Road Map

The main open work is in the models: the segmentation model needs a new version to improve mask accuracy, and the disease detection model, trained on single-leaf phone photos, needs more labelled drone images. See the [Future Road Map (2026)](https://github.com/spsaswat/plantdis/wiki/2026-Future-Road-Map) page for the details. The 2025 team's roadmap is on the [Future Road Map (2025)](https://github.com/spsaswat/plantdis/wiki/Future-Road-Map) page.
