## Sprint Review

### Sprint Goal Review

The Sprint Goal was achieved. The team installed the existing PlantDis app, tested it on macOS, iOS, Android, Windows and Linux, and fixed the macOS and iOS launch problems. Testing showed that the app worked well on macOS, iOS, Android and Windows, but that uploading photos on Windows often failed, the Windows login and Google sign-in did not work, and Linux was not usable because of Firebase.

The team found that Firebase Cloud Storage was no longer available on the free plan, which explained the upload failures. With the client, it decided to make the desktop guest mode run locally without Firebase. A local storage solution was implemented for Windows.

### Completed Work

- Installed the software and set up the development environment on all team members' devices (Issue #129).
- Tested the app on mobile and desktop platforms and recorded the compatibility results (Issue #130).
- Fixed the macOS launch problem, the macOS camera and photo selection, and added the Google sign-in configuration (Issue #131).
- Implemented local storage on Windows (Issue #132).
- Identified and documented the Windows login and Google sign-in problems (Issue #133).
- Demonstrated the app on Windows to the client and reported the upload error.
- Identified that the free Firebase plan no longer supports Cloud Storage and that the Blaze plan would be needed, with current usage of about 200 MB out of 5 GB.
- Proposed an offline-first workflow: select or take a photo, run detection locally, display the result, and upload only if needed.

### Incomplete or Continuing Work

- The Linux compatibility problem with Firebase was still open at the end of the sprint.
- The Android Scan Plant feature failed occasionally and needed continued observation.
- Local guest mode on the other desktop platforms (macOS and Linux) still had to be implemented.
- Whether the local storage approach meets the client's requirements still had to be confirmed.

### Stakeholder Feedback

In Week 4 the client introduced the background and purpose of the system and explained that new tasks would be assigned every week. In Week 5 the client acknowledged the Linux problem and advised the team to investigate it step by step. The client asked the team to prioritise the Windows upload error and recommended temporarily replacing cloud storage with local storage to isolate the cause. In Week 6 the client decided that guest mode in the desktop version should work fully locally without Firebase and that the mobile version should not be modified at this stage. The client also asked for more detailed code comments, and for sprint tasks to be recorded in GitHub, with the Jira records migrated to it.

### Sprint Outcome

The Sprint gave the team a clear picture of the state of the existing app on each platform. It turned the early upload and platform problems into a clear direction: a local-first guest mode on desktop, with cloud features kept for normal login.
