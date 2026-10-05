## Sprint Product Backlog Items (PBIs)

| Priority | PBI | Description | Owner | Estimate | Status |
| ---: | --- | --- | --- | --- | --- |
| 1 | [Issue #129: Install the software on devices](https://github.com/spsaswat/plantdis/issues/129) | Install Android Studio, an emulator and a coding platform, and set up the existing PlantDis project. | All team members | Small | Completed |
| 2 | [Issue #130: Test the software](https://github.com/spsaswat/plantdis/issues/130) | Test the current version of the app on mobile and desktop platforms and evaluate compatibility. Yubin Zhan tested macOS, Hanxiao Ma tested Windows and Mukul Sharma tested Linux. | Yubin Zhan, Hanxiao Ma, Mukul Sharma | Medium | Completed |
| 3 | [Issue #131: MacOS & iOS issue fixed](https://github.com/spsaswat/plantdis/issues/131) | Fix the macOS launch problem (Keychain Sharing), the macOS camera button (open file selection instead), the macOS photo selection (file-access entitlement), and add the Google sign-in configuration. | Yubin Zhan | Medium | Completed |
| 4 | [Issue #132: Implement Windows local storage](https://github.com/spsaswat/plantdis/issues/132) | Store data locally on Windows so that the app no longer depends on Firebase Storage for uploads. | Development Team | Large | Completed |
| 5 | [Issue #133: Windows login/google-auth issue](https://github.com/spsaswat/plantdis/issues/133) | Investigate why Windows cannot log in with an existing account and why the Google sign-in plugin is incompatible with the Windows Flutter process. | Development Team | Medium | Completed |
| 6 | Linux Firebase Compatibility Investigation | Investigate why the app does not work on Linux because of Firebase, step by step, to find out whether the cause is configuration, platform support or the Firebase integration. | Mukul Sharma | Medium | In Progress |
| 7 | Project Documentation | Keep the meeting minutes, documentation and project records up to date. | Zongjing Han | Ongoing | In Progress |

### PBI Planning Notes

The client explained that new tasks would be assigned each week to support incremental development. If significant compatibility problems were found across operating systems, the team could discuss switching to a web-based version with the client.

After the Week 5 meeting the team agreed to remove the desktop app from the immediate focus and concentrate on the Windows upload problem, which led to Issue #132.
