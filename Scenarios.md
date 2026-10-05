# Scenarios

## Table of Contents
- [Introduction](#introduction)
- [Commercial Farming](#commercial-farming)
- [Precision and Drone-Based Farming](#precision-and-drone-based-farming)
- [Agricultural Research](#agricultural-research)
- [Rural Extension Services](#rural-extension-services)
- [Hobby Gardening](#hobby-gardening)
- [Project Maintenance](#project-maintenance)

## Introduction

Scenarios illustrate how different users interact with the PlantDis application in real-world contexts, showing step-by-step workflows from problem identification to resolution. Each scenario follows a specific persona through their journey of using the app to address a plant health challenge.

## Commercial Farming

### Scenario 1: Diagnosing Apple Scab on a Commercial Farm

**Actor:** Emma, medium-scale farm owner

**Preconditions:**
- Has PlantDis app installed on smartphone
- Has registered account
- Has apple trees showing signs of disease

**Steps:**
1. Emma notices unusual spots on her apple tree leaves during farm inspection
2. Opens PlantDis app and logs in to her account
3. Selects "Apple" from the plant type list on the main page
4. Takes a photo of the affected leaf using the app's camera feature
5. The app processes the image using MobileNetV2 model
6. Receives diagnosis: "Apple Scab" with 95% confidence level
7. Reviews detailed information about symptoms, causes, and treatments
8. Clicks "Chat with AI Assistant" for personalized advice
9. Asks: "What is the best fungicide for Apple Scab in California?"
10. Receives region-specific treatment recommendations
11. Saves the diagnosis for future reference

**Postconditions:**
- Successfully identifies the disease affecting her orchard
- Obtains actionable treatment recommendations
- Implements treatment plan to prevent crop loss

## Precision and Drone-Based Farming


### Scenario 5: Batch Disease Screening from a Drone Image **[Sprint 6 updated]**

**Actor:** Daniel, large-scale crop operations manager

**Preconditions:**
- Has captured a drone image covering a section of the field
- Has PlantDis app installed with the drone batch-processing feature
- Has registered account

**Steps:**
1. Daniel selects a drone image covering multiple plants; the app confirms it looks like a drone capture
2. On the "Choose segmentation mode" screen he selects "Manual segmentation"
3. In the mask editor he traces the outline of each leaf he wants analysed with the Pen and chooses "Add mask" before starting the next leaf
4. Corrects mistakes with Erase, Undo or "Delete selected", using the in-app help if he is unsure how a tool works
5. Chooses "Process" to submit all leaf masks together as a batch
6. The app processes the batch and shows a processing-status indicator
7. Reviews the batch summary showing overall disease frequency across the image
8. Opens individual leaf results to see each leaf's specific diagnosis
9. Flags the affected areas for on-the-ground follow-up

**Postconditions:**
- Screens many leaves across a large field in a single submission
- Identifies which specific areas of the field need urgent attention
- Reduces the time spent photographing and uploading leaves individually

### Scenario 7: Analysing a Large SAM Mask File from a Drone Image **[Sprint 6 new]**

**Actor:** Daniel, large-scale crop operations manager

**Preconditions:**
- Has a drone image and a SAM mask file (.npy) generated for that exact image, containing hundreds of leaf masks (for example 702)
- Has the PlantDis desktop app installed
- Is using the mask editor for the first time and has not been trained on it

**Steps:**
1. Selects the drone image and chooses "Automatic segmentation (from SAM masks)"
2. Loads the .npy file; the app imports all masks without a 512-mask limit
3. Opens the help (question mark) in the editor and follows the "How to review leaf masks" guide
4. Checks the coloured masks on the image, selects a wrongly shaped one and corrects it with Pen and Erase
5. Deletes an extra mask and adds a mask for a leaf that was missed
6. Chooses "Process" and watches the completed/total progress
7. The batch of 702 masks finishes in about 3 minutes, compared with about 15 minutes before the performance fix
8. Reviews the batch summary and opens individual leaf results for the leaves that need attention

**Postconditions:**
- Analyses a whole drone image in a single run without splitting the mask file
- Learns the mask editor from the in-app help without separate training
- Receives per-leaf results; their accuracy depends on the disease model in use, and an updated client model is still to be integrated

## Agricultural Research

### Scenario 2: Analyzing Disease Resistance in Crop Varieties

**Actor:** Dr. Sarah Williams, senior plant scientist

**Preconditions:**
- Has collected leaf samples from multiple tomato varieties
- Needs to identify disease patterns for research
- Has research-level access to the app

**Steps:**
1. Opens PlantDis app on her tablet and logs in with research credentials
2. Selects "Tomato" as the plant type
3. Uploads multiple images (20) from her device's gallery
4. App processes each image, providing individual diagnoses
5. Views summary report showing disease frequency across samples
6. Identifies varieties with higher resistance to specific diseases
7. Exports data to CSV file for further statistical analysis
8. Uses visualization tools to identify patterns over time
9. Makes notes on resistant varieties for breeding program

**Postconditions:**
- Efficiently analyzes large dataset of leaf images
- Identifies patterns in disease resistance across varieties
- Informs research directions and breeding strategies

### Scenario 6: Reviewing and Correcting Automatic Segmentation Before Diagnosis

**Actor:** Dr. Sarah Williams, senior plant scientist

**Preconditions:**
- Has uploaded a batch of leaf images for research analysis
- The app's automatic segmentation feature is enabled

**Steps:**
1. Uploads a batch of leaf images from her device's gallery
2. The app automatically detects and segments the leaf region in each image
3. Reviews the auto-generated masks before disease analysis
4. Notices one image's mask incorrectly includes background area
5. Uses the brush tool to add the missing leaf area and the eraser tool to remove the incorrect background
6. Confirms the corrected mask
7. Submits all confirmed leaf masks for disease analysis
8. Receives an individual diagnosis for each corrected leaf

**Postconditions:**
- Ensures inaccurate automatic segmentation does not distort her research results
- Obtains reliable per-leaf diagnoses even when the underlying segmentation model is imperfect

## Rural Extension Services

### Scenario 3: Providing Offline Diagnosis in Remote Areas

**Actor:** Ahmed, agricultural extension officer

**Preconditions:**
- Working in rural area with poor internet connectivity
- Visiting farmer with potato plants showing disease symptoms
- Has PlantDis app with offline capabilities

**Steps:**
1. Ahmed visits a small farm in rural Egypt with limited connectivity
2. Farmer shows him potato plants with wilting leaves
3. Opens PlantDis app on his Android smartphone
4. Switches to offline mode due to lack of internet
5. Selects "Potato" from the plant type list
6. Takes photos of affected leaves
7. App processes images locally and diagnoses "Potato Late Blight" (90% confidence)
8. Views treatment recommendations in Arabic (his preferred language)
9. Uses text-to-speech feature to read out diagnosis to illiterate farmer
10. Explains treatment steps and demonstrates proper fungicide application
11. App saves diagnosis data to sync later when internet is available

**Postconditions:**
- Successfully diagnoses disease without internet access
- Farmer receives accessible treatment information
- Diagnosis data is preserved for later synchronization

## Hobby Gardening

### Scenario 4: Treating Early Blight in Balcony Plants

**Actor:** Li Hua, urban gardener

**Preconditions:**
- Has tomato plants with yellowing leaves and dark spots
- Uncertain if problem is disease or care-related
- Limited gardening knowledge

**Steps:**
1. Opens PlantDis app on smartphone
2. Signs in using Google account for convenience
3. Selects "Tomato" as the plant type
4. Uploads photo of affected leaves from gallery
5. Receives diagnosis: "Early Blight" with 85% confidence
6. Reviews non-technical explanation of the fungal disease
7. Reads recommended treatments (removing infected leaves, improving air circulation)
8. Immediately removes affected leaves following app guidance
9. Uses AI chat feature to ask: "How can I prevent Early Blight in my tomato plants?"
10. Receives preventive tips like avoiding overhead watering
11. Joins in-app gardening community to learn from other members

**Postconditions:**
- Successfully identifies and treats tomato plant disease
- Learns preventive measures for future gardening
- Connects with community for ongoing support

## Project Maintenance

**[Sprint 6 new]**

### Scenario 8: Taking Over the Project and Verifying a Change on Every Platform **[Sprint 6 new]**

**Actor:** Maya, incoming project maintainer

**Preconditions:**
- Has joined the project for a new semester and has not worked with the code before
- Develops on Windows; teammates use macOS and Linux
- The previous team is not available for questions

**Steps:**
1. Reads the README to learn what PlantDis does, its inputs and outputs, how it was validated, and how the code is organised
2. Follows the setup instructions to clone the repository, install the dependencies and start the app in local guest mode
3. Runs the test suite locally and sees it pass
4. Fixes a bug and pushes the change
5. The CI pipeline runs the tests and analysis, builds an Android debug APK, and runs debug builds for iOS, Windows, macOS and Linux
6. One platform build fails because of a dependency problem; she reads the log, fixes the dependency and pushes again
7. All checks pass and the change is merged
8. Records the change and any new risk in the wiki for the next team

**Postconditions:**
- Gets a working build without help from the previous teams
- Finds platform-specific breakage before it reaches users
- Leaves documentation and a passing pipeline for the next maintainer 