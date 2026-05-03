## Meeting Overview
This meeting mainly focused on the client demonstration of the Desktop App. The team presented the current progress of the desktop version and confirmed two existing issues and several new requirements for the next development stage.

## Bugs Identified
**1. Mobile App Error**

An error was found in the mobile app. Based on the initial discussion, this issue may be related to incomplete page display, layout overflow, or some UI components not being rendered properly.

**2. Desktop App Does Not Process Automatically**

The desktop app currently does not start processing automatically after the user selects or uploads an image. Instead, the user needs to click once manually to trigger the process.

This is inconsistent with the mobile app, where the analysis starts automatically after image selection. The desktop app should be updated to follow the same workflow as the mobile version.

 

## New Requirements Confirmed

**1. Add a Local Mode Switch**

The client requested a Local Mode switch to control whether the app runs in local mode.

Expected implementation:

Add a Local Mode switch in the app interface.

When Local Mode is enabled, the app should mainly use local processing.

When Local Mode is disabled, the app can use the normal workflow depending on platform support.

**2. Create a Linux Sub-Issue for Local-Only Mode**

The client confirmed that the Linux version only needs to support local-only mode at this stage. Full online or cloud functionality is not required for Linux.

**3. Upload Builds for Three Platforms to the Project Root Directory**

The client requested that the program files for the three platforms be uploaded to the project root directory, so they can be easily accessed and tested by the client or tutor.

**4. Create a New Milestone and Link Related Issues**

The client requested a new GitHub milestone for the next stage of work. Previous related issues should be linked to this milestone for better tracking and management.