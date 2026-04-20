## Pre-Meeting Issues

**1. Platform Compatibility**

Based on our recent testing, the application currently works well on several platforms:
- macOS
- iOS
- Android
- Windows

However, we encountered issues on the following platforms:

- Windows: Sometimes the image upload fails or does not respond correctly
- Linux: Encountered compatibility issues with Firebase

**2. Local Code Modifications**

Some code changes were made locally to improve functionality and fix minor issues.
Before pushing these changes to the repository, we would like the client to:
- review the modifications
- confirm whether the changes are appropriate
- advise whether we should push the updated code

## Meeting Discussion Summary
The meeting focused on current cross-platform issues, especially problems related to Windows, Linux, and Firebase configuration.

**1. Linux usability**

The team reported to the clients that the application currently does not work properly on Linux, mainly due to Firebase compatibility issues.
The clients acknowledged the problem and advised the team to investigate the issue step by step to determine whether the problem is related to configuration, platform support, or Firebase integration.
At this stage, the issue remains open and will require further technical investigation.

**2. Windows demo and upload issue**

A demo of the application on Windows was presented to the clients during the meeting. During testing, it was observed that uploading photos to Windows consistently caused errors.
After reviewing the issue, the clients suggested that the team should prioritise fixing the Windows upload problem, as Windows testing is currently critical for ensuring basic system stability.

**3. Android scan plant issue**

The team also reported that on Android devices, the Scan Plant feature occasionally fails, although it works correctly most of the time.
This indicates that the issue may be intermittent rather than a complete system failure. The team will continue monitoring this behaviour in future testing.

**4. Firebase / configuration issue**

During the discussion, the team raised the issue of Firebase access and configuration with the clients. The clients suggested that the team should carefully review the Firebase configuration and investigate the issue step by step to identify the root cause.
It was noted that after modifying the Firebase configuration, the image upload feature could function again, suggesting that configuration may be a key factor affecting the system behaviour.

**5. Local storage instead of cloud**

To address the Windows upload issue, the clients recommended temporarily replacing cloud storage with local storage. This approach could reduce dependency on Firebase and help isolate the cause of the upload errors.
Based on this discussion, the team agreed to temporarily remove the Desktop app from the immediate development focus and concentrate on fixing critical issues, particularly the Windows upload problem. As a result, one of the main tasks for this week is to implement a local storage solution so that the local version of the system can work independently from cloud services.

## Main Tasks for This Week
Prioritise fixing the Windows upload error and investigating Firebase access/configuration issues.
Focus this week on making the local version work. Store data locally instead of relying on cloud storage for now.