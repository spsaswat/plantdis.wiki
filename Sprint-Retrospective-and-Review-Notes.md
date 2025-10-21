## Why we do

- **User value & field reality.** Stakeholders wanted a practical, offline-capable plant-disease tool with clear guidance, fast inference, and simple UX for non-technical users. Tutor and client feedback in early sprints emphasized aligning vision, personas/stories, and model choice with mobile deployment and responsible-AI usage.  
  - [GitHub]

- **Accuracy + usability together.** Leads endorsed MobileNetV2 for detection speed/accuracy and asked the team to prioritise Mask R-CNN segmentation with mobile optimisation; later, tutor guidance added a need for a clear user guide to interpret model outputs responsibly.  
  - [GitHub] (+1)

- **Sustainable delivery.** By mid project, advice focused on requirements traceability, decomposing epics to small testable tasks, and avoiding weekend overrun—pushing the team toward disciplined, sustainable iteration.  
  - [GitHub]


## What we do

- **End-to-end user journey.** Built the flow from image upload → model inference (detection + segmentation) → AI suggestion → result display; introduced a public intro website and demo path.  
  - [GitHub] (+1)

- **Model development & gains.** Trained and retrained models (e.g., fine-tuned Mask R-CNN) with dataset expansion/merging; reported >90% IoU/accuracy on segmentation after augmentation/tuning and >96% accuracy for a leaf-species MobileNetV2 classifier; continued targeted class expansion.  
  - [GitHub] (+1)

- **Platform readiness.** Addressed iOS build issues (Google Sign-In upgrade), added CI/CD with GitHub Actions, and packaged for multi-format runtime (TF.js/TFLite/ONNX) to balance size/latency/accuracy.  
  - [GitHub]

- **Quality & documentation.** Maintained burndown/velocity, captured meeting minutes, and produced sprint review/retrospective pages with stakeholder feedback and actions; Sprint-5 testing surfaced a critical UI/format blocker in AI Suggestion (light-mode unreadable + Markdown vs plain-text mismatch).  
  - [GitHub] (+1)

- **Closure deliverables.** Sprint-6 focused on consolidating outputs, test reports, and final presentation prep; confirmed individual contributions and handover path.  
  - [GitHub]


## How we do

- **Team structure & cadence.** Three sub-teams (ML/CV, Full-stack, Data) with fixed weekly meetings (tutor + client + internal), plus Teams for quick clarifications; clearer role specialisation and work-record updates over time.  
  - [GitHub] (+1)

- **Backlog discipline.** Moved from broad themes to small, testable issues with acceptance criteria; requirement-to-issue traceability and stakeholder note-taking instituted mid-project.  
  - [GitHub]

- **Engineering hygiene.** Branch/PR norms, `.gitignore` hygiene, CI/CD pipeline, and routine benchmarking/testing; addressed dependency and platform frictions as they arose.  
  - [GitHub]

- **Data-driven iteration.** Used failure cases to drive targeted data collection/augmentation and retraining; merged new and existing segmentation datasets to lift robustness.  
  - [GitHub]

- **Risk/issue management.** Raised and tracked blockers (e.g., AI Suggestion UI/format conflict) with owner + plan; kept burndown/velocity visible to maintain delivery predictability.  
  - [GitHub] (+1)


## Summary

Across S1–S6, PlantDis evolved from concept to a demo-ready product that is **usable, explainable, and maintainable**. The team delivered a coherent user journey, measurable model gains, and production-minded engineering (CI/CD, platform fixes). Process maturity improved via requirements traceability, small issues, and disciplined meetings. Remaining focus areas include (i) **multi-platform inference trade-offs** (size/latency/accuracy), (ii) **class-imbalance and targeted data expansion**, and (iii) **front-/back-end contract alignment** (e.g., Markdown vs plain-text). For showcase and handover, lock a **stable demo script** (with one edge case + offline fallback), publish a succinct **Responsible-AI user guide**, and finalise **OAuth + minimal compliance checklist** so the project can move from “demo-ready” to “deployable with confidence.”  
- [GitHub] (+2)  
- [GitHub] (+2)
