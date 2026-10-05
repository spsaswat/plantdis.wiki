## Sprint Retrospective

### What Went Well

- The team discussed the tutor's suggestions with the client before adding them to the plan, so each new issue had clear stakeholder support.
- CI/CD worked as a quality-control process: it exposed bugs in new features and failing tests inherited from the previous team, so they were found and fixed earlier.
- The team reviewed inherited behaviour instead of assuming it was correct, and removed unnecessary rendering and a legacy 100 ms delay. Processing the 702-mask file dropped from about 15 minutes to about 3 minutes.
- The team prioritised CI/CD over optional visual changes and agreed this with the client.
- Responsibilities were divided clearly: Hanxiao Ma completed the technical issues while the other members continued data labelling.
- The team recognised that a retired hosted model can break a feature and fixed it with a "latest" model alias.

### What Could Be Improved

- Model integration depends on a model that only the client can provide, so Issue #159 could not progress. The team should agree earlier on a delivery date for external inputs, or prepare the integration with a placeholder.
- The processing time was first measured only when the file was tested with the client. Performance should be checked with representative large files earlier in development.

### What We Learned

- Application workflow correctness and model prediction correctness are different. CI and application tests validate software reliability; the updated model and representative mask files are needed to validate accuracy and end-to-end performance.
- Delivering working features is not enough; clear instructions are needed for new users to understand workflows such as mask editing and mask import.
- A pipeline that builds every supported platform finds problems such as dependency and SDK incompatibilities that a single-platform build misses.

### Improvements for the Next Sprint

- Integrate the updated model as soon as the client provides it, and check the analysis results.
- Benchmark the processing time of a complete mask file with the updated model and report it to the client.
- Review possible formats and define the scope of the user guide.
- Continue fixing bugs and test failures found by CI/CD, and keep the pipeline passing.
- Complete the assigned data labelling tasks.
