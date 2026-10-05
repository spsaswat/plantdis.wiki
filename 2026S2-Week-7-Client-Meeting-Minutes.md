## Meeting Overview

- **Date:** Sep 21, 2026
- **Participants:** Yubin Zhan, Hanxiao Ma, Sharma Mukul, Zongjing Han, Saswat Panda
- **Meeting purpose:** Review the newly added User Guidance feature, collect feedback from the client and tutor, and determine the development priorities for the coming week.

## Meeting Discussion Summary

The team demonstrated the **User Guidance** feature added during the previous week. Both the client and tutor were satisfied with the implementation and agreed that the guidance provides useful support for users when navigating the application.

Following the demonstration, the tutor suggested further improving the project's **CI/CD workflow** to strengthen automated build and testing coverage. The team discussed this suggestion with the client, who agreed that improving CI/CD would be valuable. Based on this feedback, the team decided to prioritise CI/CD improvements for the coming week.

Two new GitHub issues were created:

- [**Issue #160 – Add CI build checks for iOS, Windows, macOS, and Linux**](https://github.com/spsaswat/plantdis/issues/160)
- [**Issue #161 – Fix Flutter test failures and add tests to CI**](https://github.com/spsaswat/plantdis/issues/161)

The tutor also suggested that, if additional time is available, the team could further improve the visual design of the application, such as adjusting background colours, font sizes, and other UI presentation elements. After discussion, the team agreed that these improvements are lower priority than CI/CD because they do not directly affect the application's core functionality or reliability. Therefore, the team will focus on completing the CI/CD work first, and the additional visual improvements will remain optional depending on available time.

## Stakeholder Engagement

Both the client and tutor provided positive feedback on the newly implemented **User Guidance** feature.

The tutor proposed improving the CI/CD workflow, and the team discussed this recommendation directly with the client before adding it to the development plan. The client agreed with the proposal, leading to the creation of [**Issue #160**](https://github.com/spsaswat/plantdis/issues/160) and [**Issue #161**](https://github.com/spsaswat/plantdis/issues/161).

The tutor's additional suggestion regarding UI visual improvements was also considered by the team. However, after evaluating its importance relative to the CI/CD work, the team decided to treat it as an optional enhancement rather than a current development priority.

## Risks and Responses

- **Insufficient cross-platform build validation:** Without automated build checks, platform-specific problems may not be detected early. The team will address this through [**Issue #160**](https://github.com/spsaswat/plantdis/issues/160) by adding CI build checks for iOS, Windows, macOS, and Linux.
- **Existing Flutter test failures:** Current test failures may reduce confidence in automated testing and make future regressions harder to detect. [**Issue #161**](https://github.com/spsaswat/plantdis/issues/161) will address the existing failures and integrate tests into CI.
- **Limited development time:** Implementing additional visual customisation could distract from higher-priority reliability work. The team therefore prioritised CI/CD improvements and will only consider additional UI improvements if sufficient time remains.

## Action Items

| Action Item | Owner | Status |
| --- | --- | --- |
| Complete [**Issue #160 – Add CI build checks for iOS, Windows, macOS, and Linux**](https://github.com/spsaswat/plantdis/issues/160). | Team | Planned |
| Complete [**Issue #161 – Fix Flutter test failures and add tests to CI**](https://github.com/spsaswat/plantdis/issues/161). | Team | Planned |
| Validate the updated CI/CD workflow across supported platforms. | Team | Planned |
| Continue monitoring feedback on the newly added User Guidance feature. | Team | Ongoing |
| Consider additional UI visual improvements if time permits. | Team | Optional |

## Reflection and Improvement

The positive feedback on the **User Guidance** feature confirmed that incorporating tutor and client feedback into development can result in practical improvements to the user experience.

The discussion also highlighted the importance of prioritising tasks based on their value to the project. Although additional visual improvements could enhance the appearance of the application, the team determined that improving CI/CD would provide greater value by strengthening build reliability, automated testing, and cross-platform compatibility.

Rather than immediately implementing every suggestion, the team evaluated the relative importance of the proposed improvements and agreed with the client on a clear priority. Going forward, the team will complete the CI/CD improvements first and only proceed with additional visual enhancements if sufficient development time remains.