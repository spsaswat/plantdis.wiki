## Date
**Apr 29, 2025**

## Participants
**Srikanth Polisetty, Zezhou Wang, Runfeng Li, Yifan Jiang, Haoxiang Wang, Xiaoyu Li, Yuqian Zhang, Jinwen Wu, Saswat Panda (Client), Ming Dao (Client), Yash Srivastava (Client’s Coworker)**

## Goals
- Cross-check sub-team progress and prepare demos for the client meeting  
- Present mobile UI, model demos, and results to clients  
- Assign and track current issues via GitHub  

## Discussion Topics

| Time | Item | Presenter | Notes |
|------|------|-----------|-------|
| **Start of the Day Team Meeting (10:30–11:00)** | 1. Cross-check progress among sub-teams and members<br>2. Present current results<br>3. Identify technical issue with GPU detection on APPN office machine<br>4. Prepare demos for client meeting | Team | - APPN office equipment could not detect local GPU, blocking the data labeling process and requiring urgent resolution.<br>- Demo materials for client meeting were prepared. |
| **Client Meeting (12:30–12:50)** | 1. Present sub-team progress<br>2. Show mobile UI and segmentation model demo<br>3. Report detection model accuracy<br>4. Discuss integration steps | Team, Saswat Panda, Ming Dao | - Clients reviewed progress and praised demo work.<br>- Discussion on upcoming Flutter-ML integration.<br>- New task items and technical issues were identified. |
| **End of the Day Team Meeting (16:30–17:00)** | 1. Assign problems to sub-teams<br>2. Update GitHub issues<br>3. Address Flutter-Firebase integration bugs | Team | - Tasks were distributed accordingly.<br>- GitHub issues updated.<br>- Partial fixes for Flutter-Firebase integration bugs. |

## Action Items
- Resolve GPU detection issue on APPN equipment  
- Continue preparing mobile platform for model integration  
- Create and update GitHub issues reflecting new tasks  
- Address Flutter-Firebase integration bugs  

## Sprint 2 Review Summary
Communication evolved from formal meetings led by mentors to direct and informal interactions through tools like Microsoft Teams. Challenges were communicated transparently, and client responses were positive. Key improvements include:
- More thorough task breakdown before committing
- Buffer time in timelines
- Clearer scope expectation setting  

## Stakeholder Feedback
- Clients praised sub-team coordination and timely delivery.
- A delay in UI/UX was handled agilely by the full-stack team.
- Model performance improved: test accuracy reached **98.59%** using a 70/15/15 split (previously 98.2%).

## Sprint Retrospective

**What Went Well**
1. High milestone completion: M1, M2, M3, M6 fully done.  
2. Rapid response to GPU-related challenges.  
3. Successful demo delivery: Mobile UI, segmentation model, detection model (98%+ accuracy).  

**What Didn’t Go Well**
- Version control mishap: 5,000+ files due to `.gitignore` misconfiguration.  
- Code integration conflicts slowed development.  
- Client concern over Gemini integration pace, later recovered.  

**Actions**
- Review Git workflow during meetings  
- Enhance sub-team coordination  
- Maintain quick communication on blockers  

## Adjustments for Next Sprint

1. **Mobile Integration Plan**: Define APIs, conversion flow, and performance benchmarks.  
2. **LLM-Based Analysis Optimization**: Refine prompts, fallback mechanisms, improve relevance.  
3. **Expanded Mobile Testing**: Test new features across devices and simulate real-world use.  
4. **Image-to-Analysis Automation**: Streamline the pipeline from upload to result generation.  
5. **Documentation Mechanism**: Enforce regular doc reviews tied to major updates.
