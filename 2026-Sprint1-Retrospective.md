## Sprint Retrospective

### What Went Well

- Each member tested a different platform, so macOS, Windows and Linux were checked in parallel.
- The team presented a live Windows demonstration, which let the client see the upload error and give practical advice.
- The client's suggestion to replace cloud storage with local storage helped the team separate application problems from Firebase configuration problems.
- The team found the cause of the upload failures (the Firebase plan limitation) and proposed a simpler offline-first workflow instead of only working around the error.

### What Could Be Improved

- Some code changes were made locally before the client had reviewed them; the team asked the client whether they were appropriate before pushing.
- The Firebase storage limitation was found only after upload failures had been observed on several platforms.

### What We Learned

- Platform differences, especially Firebase and plugin support on Windows and Linux, can break features that work on mobile.
- Depending on cloud services for every step (upload, detection, download, display) adds complexity and makes the app harder to maintain and unusable offline.
- A free-tier limitation can be the real cause of failures that look like application bugs.

### Improvements for the Next Sprint

- Make desktop guest mode work fully locally without Firebase.
- Add detailed comments to each module and function.
- Record sprint tasks in GitHub and migrate the Jira records.
- Keep the mobile version unchanged and confirm the offline-first workflow with the client.
