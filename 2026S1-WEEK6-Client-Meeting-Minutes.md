## Pre-Meeting Issues

**1. Windows login issue identified during testing**

**2. Firebase Storage Limitation**
→ The free-tier Firebase storage cannot be accessed.
→ Using Firebase storage would require upgrading to a paid plan.

**3. Local Storage Implementation**
→ Local storage has been implemented successfully.
→ However, it is unclear whether this approach satisfies client and project requirements.
→ Needs confirmation from the client.

## Meeting Discussion Summary

**1. Firebase Storage Issue**

The team reported that the Firebase free-tier plan no longer supports Cloud Storage, which is causing upload failures across platforms.
It was explained that upgrading to the Blaze (pay-as-you-go) plan would resolve this issue, and that current usage remains within the free quota (approximately 200 MB out of 5 GB).
The team requested confirmation on whether to proceed with upgrading.

→ **Client responded with the following decisions**: 

a) Guest mode in the desktop version should operate fully locally without Firebase interaction. 

b) The mobile version should not be modified at this stage

**2. Guest Mode Design**

The team identified that the current guest login still interacts with Firebase by creating an account and uploading data.
To better support offline functionality, the team proposed modifying guest mode to operate entirely locally without Firebase interaction.

**3. Photo Upload and Detection Workflow**

The team highlighted that the current workflow involves multiple Firebase interactions, which increases system complexity and reduces maintainability.

* Current workflow:
Select/take photo → Upload → Detection → Download → Display → Upload result

* Proposed workflow:
Select/take photo → Local detection → Display result → Upload if needed

This proposed change aims to support offline-first functionality and simplify system design.
The team requested client feedback on this modification.

**4. Code Quality Improvement**

→ More detailed comments are required
→ Each module and function should be clearly explained

**5. Project Management & Documentation**

→ Sprint tasks must be recorded in GitHub
→ Jira records should be migrated for consistency