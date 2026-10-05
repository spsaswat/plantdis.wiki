## Meeting Overview
This meeting reviewed progress on the requirements confirmed in Week 8 (the Local Mode switch, local-only mode for Linux, and the two bugs found in the demonstration) and continued the data labelling work.

## Progress Update

The team completed the tasks assigned in Week 8:

* **Save data on cloud switch ([Issue #142](https://github.com/spsaswat/plantdis/issues/142)):** a switch labelled "Save data on cloud" was added to the welcome screen below the guest option, on by default. When it is on, the login, Google sign-in and guest options are shown and use Firebase. When it is off, only guest mode is shown and the app runs without Firebase.
* **Linux local-only mode ([Issue #143](https://github.com/spsaswat/plantdis/issues/143)):** the Linux app always uses guest mode and no longer shows the login and Google buttons.
* **Cloud mode for Windows:** cloud mode is now supported on Windows, and the API configuration is bundled with the builds.
* **Mobile app error fixed ([Issue #144](https://github.com/spsaswat/plantdis/issues/144)):** the right-overflow error on the Android app was fixed.
* **Desktop processing fixed ([Issue #145](https://github.com/spsaswat/plantdis/issues/145)):** segmentation now runs automatically in guest mode after an image is selected, matching the mobile app.
* **CI:** an API-key configuration problem in the CI build was fixed.
* **Milestone tracking:** Milestone 2 was closed, and new Milestones 3 (Desktop Model Update and bugfix) and 4 (MobileApp feature optimise) were created and linked to the related issues, as requested in Week 8.

## Data Labelling
The team members continued labelling plant leaf images.

## Action Items

| Action Item | Owner | Status |
| --- | --- | --- |
| Add a Local Mode switch ([Issue #142](https://github.com/spsaswat/plantdis/issues/142)) | Team | Completed |
| Make Linux local-only ([Issue #143](https://github.com/spsaswat/plantdis/issues/143)) | Team | Completed |
| Fix the mobile app overflow error ([Issue #144](https://github.com/spsaswat/plantdis/issues/144)) | Team | Completed |
| Make the desktop app process automatically ([Issue #145](https://github.com/spsaswat/plantdis/issues/145)) | Team | Completed |
| Create a new milestone and link related issues | Team | Completed |
| Continue data labelling | All Team Members | In Progress |
