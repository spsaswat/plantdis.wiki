## Sprint Retrospective

### What Went Well

- The team completed all the issues created in the sprint, including the new requirements and bug fixes that came from the Week 8 demonstration.
- Work was divided clearly by platform and issue, so macOS, Windows and Linux were handled in parallel.
- The team replaced a deprecated dependency (`tflite_flutter`) instead of working around the failure.
- Testing with the client's images exposed model name and label order problems, and the team fixed them against the client's specification.
- The client's feedback was turned into GitHub issues and milestones, so each request could be tracked.

### What Could Be Improved

- The constant 70% confidence was reported to the client before the cause was found; the model loading failure should have been caught by checking the model outputs earlier.
- The detector model names and label order did not match the specification at first and needed several corrections.
- CI failed several times because of dependency, Flutter version and API-key configuration problems.

### What We Learned

- Model file names and label order must exactly match the specification, otherwise the app can show plausible but wrong results.
- A model that fails to load can silently fall back to a default, so a constant output value is a sign to check the model loading.
- Platform-specific problems (Windows libraries, macOS entitlements, Linux Firebase) are easiest to find when each platform is tested by a different member.

### Improvements for the Next Sprint

- Check model outputs with the client's test images before each demonstration.
- Keep the CI pipeline passing after dependency and configuration changes.
- Continue data labelling and start the drone-image work requested by the client.
