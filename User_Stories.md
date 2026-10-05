# User Stories

## Table of Contents
- [Farmers](#farmers)
- [Agricultural Scientists and Researchers](#agricultural-scientists-and-researchers)
- [Students and Educators](#students-and-educators)
- [Home Gardeners](#home-gardeners)
- [Agricultural Professionals](#agricultural-professionals)
- [Precision and Drone-Based Farming](#precision-and-drone-based-farming)
- [Maintainers and Developers](#maintainers-and-developers)

## Farmers

### User Story 1 [(Issue #22)](https://github.com/spsaswat/plantdis/issues/22)
**As a farmer**, I want the app on my phone to smoothly and quickly identify plant diseases from leaf images, so that I don't have to invest in or rely on PCs or specialized equipment for accurate analysis.

### User Story 2 [(Issue #23)](https://github.com/spsaswat/plantdis/issues/23)
**As a farmer**, I want the mobile app to have a simple, visually appealing, and intuitive interface, so that I can easily learn and quickly become proficient in using it.

### User Story 3 [(Issue #24)](https://github.com/spsaswat/plantdis/issues/24)
**As a farmer**, I want to use this application to detect multiple diseases across different plant species, so that I don't need to download or rely on multiple separate apps for similar tasks.

### User Story 5 [(Issue #26)](https://github.com/spsaswat/plantdis/issues/26)
**As a famer**, I want to directly sign up and log into the app using my existing Google or Apple account, so that I can avoid complicated and time-consuming registration processes.

### User Story 6 [(Issue #27)](https://github.com/spsaswat/plantdis/issues/27)
**As a farmer**, I want my account data stored securely so that my personal and operational information remains protected from unauthorized access or leaks.

### User Story 7 [(Issue #28)](https://github.com/spsaswat/plantdis/issues/28)
**As a farmer**, I want to chat with an AI assistant within the app to quickly obtain professional, personalized treatment recommendations for identified plant diseases, so that I can promptly take effective action and minimize crop damage and yield loss.

### User Story 9 [(Issue #28)](https://github.com/spsaswat/plantdis/issues/28)
**As a farmer**, I want to receive simple, actionable care instructions for my plants after disease identification, so that I can treat problems with common household items and basic techniques without needing specialized agricultural knowledge.

### User Story 14
**As a farmer managing large fields**, I want to take multiple leaves of different plants and upload them so I can detect early signs of crop diseases or nutrient deficiencies and take action before they spread.

### User Story 18
**As a farmer**, I want to run the application on my iOS / Android phone so that I don't have to change my device.

### User Story 23 [(Issue #166)](https://github.com/spsaswat/plantdis/issues/166) **[Sprint 6 new]**
**As a farmer**, I want the AI care suggestions to keep working when the AI provider retires or replaces a model, so that I still receive treatment advice after a diagnosis instead of an error message.

## Agricultural Scientists and Researchers

### User Story 4 [(Issue #25](https://github.com/spsaswat/plantdis/issues/25), [Issue #31)](https://github.com/spsaswat/plantdis/issues/31)
**As an agricultural scientist**, I want the mobile app to rapidly identify plant disease from images uploaded, allowing me to efficiently analyze large datasets and support my research conclusions.

### User Story 8 [(Issue #28)](https://github.com/spsaswat/plantdis/issues/28)
**As an agronomy student**, I want to capture leaf images and receive accurate disease diagnoses, including probable causes and recommended treatments, so I can confidently rely on the app without needing frequent external consultations.

### User Story 10
**As a plant pathologist**, I want to access historical disease data for specific fields and crops, so that I can analyze seasonal patterns and develop more effective preventive strategies for common regional diseases.

### User Story 11
**As a plant breeder**, I want to collect and analyze disease resistance data across different crop varieties, so that I can identify the most resilient genetic traits for future breeding programs and improve crop sustainability.

### User Story 12
**As an agricultural researcher**, I want to be able to upload images to the software so I can quickly and easily analyze the health of leaves.


## Agricultural Professionals

### User Story 13
**As an agricultural specialist**, I want to analyze individual leaf images so I can more easily analyze leaf diseases or growth status in different parts of a plant.

### User Story 15
**As a greenhouse grower**, I want to scan leaf images and get real-time health analysis so I can ensure optimal growing conditions and adjust factors such as humidity, temperature, or fertilization if necessary.

### User Story 16
**As an agricultural consultant**, I want to use the software to analyze leaf images from different farms so I can provide farmers with accurate and data-driven recommendations.

### User Story 17
**As an agronomist studying different crop varieties**, I want to compare leaf health data from multiple plant types so I can identify common disease patterns and provide targeted solutions. 

## Precision and Drone-Based Farming

### User Story 22 [(Issue #148)](https://github.com/spsaswat/plantdis/issues/148)
**As a large-scale farmer**, I want to upload a drone image covering multiple plants and manually mark the leaves I want analysed, so that I can screen many leaves for disease in one batch instead of photographing each leaf individually.

### User Story 19 [(Issue #148)](https://github.com/spsaswat/plantdis/issues/148)
**As a user submitting a batch of leaf regions**, I want to see an overall summary plus each leaf's individual diagnosis and processing status, so that I can quickly find which leaves need attention within a large image.

### User Story 20 [(Issue #155)](https://github.com/spsaswat/plantdis/issues/155)
**As a user**, I want the app to automatically detect and segment leaf regions in my photo and let me correct the generated mask with brush and eraser tools before analysis, so that an inaccurate automatic segmentation doesn't produce a wrong diagnosis.

### User Story 21 [(Issue #155)](https://github.com/spsaswat/plantdis/issues/155)
**As a researcher**, I want to import an existing segmentation mask (.npy) for an image and submit it directly for disease analysis, so that I can reuse prior annotation work instead of starting over.

### User Story 24 [(Issue #158)](https://github.com/spsaswat/plantdis/issues/158) **[Sprint 6 new]**
**As a first-time user of the mask editor**, I want illustrated, step-by-step help inside the editor for drawing masks by hand and for reviewing automatically generated masks, so that I can learn the workflow without separate training or documentation.

### User Story 25 [(Issue #164)](https://github.com/spsaswat/plantdis/issues/164) **[Sprint 6 new]**
**As a researcher with a large drone image**, I want to import a SAM mask file containing hundreds of leaves (for example 702 masks) without an arbitrary limit, so that I can analyse a whole image in one batch instead of splitting the file.

### User Story 26 [(Issue #165)](https://github.com/spsaswat/plantdis/issues/165) **[Sprint 6 new]**
**As a user submitting a large batch**, I want the analysis to finish in a few minutes and not slow down as it progresses, so that I can use batch analysis on real drone images without waiting for hours.

### User Story 27 [(Issue #159)](https://github.com/spsaswat/plantdis/issues/159) **[Sprint 6 new]**
**As a user**, I want the drone-specific Mask R-CNN model to segment leaves automatically while still letting me edit the resulting masks, so that I get accurate leaf regions with less manual tracing. *(Planned: waiting for the updated model from the client.)*

## Maintainers and Developers

**[Sprint 6 new]**

### User Story 28 [(Issue #160](https://github.com/spsaswat/plantdis/issues/160), [Issue #161](https://github.com/spsaswat/plantdis/issues/161), [Issue #162)](https://github.com/spsaswat/plantdis/issues/162) **[Sprint 6 new]**
**As a project maintainer**, I want automated builds on iOS, Windows, macOS, Linux and Android, and a passing test suite on every change, so that regressions and platform-specific build failures are found before they reach users.

### User Story 29 [(Issue #157)](https://github.com/spsaswat/plantdis/issues/157) **[Sprint 6 new]**
**As a new contributor or client reviewer**, I want a README that follows the Minimum Information Model (purpose, setup, inputs, outputs, validation, structure, version history), so that I can install, understand, validate and maintain the application without asking the previous team.
