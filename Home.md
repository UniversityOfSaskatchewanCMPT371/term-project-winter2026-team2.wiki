# Overview


<details open>
<summary><strong>General Overview</strong></summary>

Our groups repo containing all artifacts for our CMPT 371 team project.

This project is a component of a larger grant project which consists of working along side other teams to design virtual learning tools that support community-based health promotion for indigenous youth in Saskatchewan and interest in health science professions. ​

Our component consists of exploration-based learning, where youth explore parts of the brain, interact with structures, and complete short mini-challenges that reinforce health-promotion messages such as emotional wellness and brain health​

VR game will aim to introduce key concepts of brain anatomy, basic neurophysiology, and everyday wellness in a way that feels playful, immersive, and age appropriate. ​
The overall goal is to create a fun, engaging, and culturally respectful educational VR game designed for Indigenous youth between the ages of 8-19. 

</details>

---
# Team Members

<details>
<summary><strong>Current Team Roles & Accountability</strong></summary>

- **Test Team**
    - **Member:** Connor Hamelin
    - **Member:** Reynan Jr. Castro
    - **Member:** Charles Gamboa (Shadowing Test Lead)
    - **Member:** Joseph Obeng
    - **Member:** Purity Ochang
    - **Lead:** Derek Wassill

- **Development Team**
    - **Member:** Leif Benson  
    - **Member:** Antoinette Rubia  
    - **Member:** John Thoms  
    - **Member:** Anish Bhagat  
    - **Member:** Logan Fossenier  
  
- **Risk Manager:** Logan Fossenier
- **Build Master:** Purity Ochang
- **Project Manager:** Logan Loopkey  
  


</details>

---
# Deliverables

<details>
<summary><strong>Deliverable Status</strong></summary>

- **ID0:** Complete
- **ID1:** In Progress
- **ID2:** TBD
- **ID3:** TBD
- **ID4:** TBD
- **ID5 + Post-Mortem:** TBD
</details>

---

<details>
<summary><strong>ID0 – Infrastructure Presentation (Jan 22, 0%)</strong></summary>

- [Deliverable 0 Page](ID0)
- Infrastructure setup, tooling, and workflow confirmation
</details>

---

<details>
<summary><strong>ID1 – Increment 1 (Feb 1, 7%)</strong></summary>

- [ID1 Hand-In Page](ID1)
- Requirements specification
- Initial architecture and planning artifacts

<details>
<summary>ID1 – Presentation (Feb 5, 0%)</summary>

- [ID1 Presentation Page](ID1-Presentation)
</details>
</details>

---

<details>
<summary><strong>ID2 – Increment 2 (Feb 25, 7%)</strong></summary>

- [ID2 Deliverable Overview](ID2)
</details>

---

<details>
<summary><strong>ID3 – Increment 3 (Mar 8, 7%)</strong></summary>

- [ID3 Deliverable Overview](ID3)
</details>

---

<details>
<summary><strong>ID4 – Increment 4 (Mar 22, 7%)</strong></summary>

- [ID4 Deliverable Overview](ID4)
</details>

---

<details>
<summary><strong>ID5 + Post-Mortem (Apr 7, 15%)</strong></summary>

- [ID5 Deliverable Overview](ID5)
- [Post-Mortem](Post-Mortem)
</details>

---

# Requirements, Policies and Important Links

<details>
<summary><strong>Team Requirements (All IDs)</strong></summary>

**Core Process (Required for Every Deliverable):**
- Gitflow workflow (no squash merges)
- Minimum **3 unit tests per code contribution**
- Peer review for all PRs
- GitHub Actions CI enabled for all test levels
- Code coverage framework in place
- **Feature freeze 3 days before due date** (−5% per violation)
- Development and testing teams swap roles each ID
</details>

---

<details>
<summary><strong>Submission Requirements</strong></summary>

**Deliverable Submission Rules**
- **Single URL** pointing to all deliverable artifacts (GitHub repo, Google Drive, or OneDrive)
- **PDF format only** (frozen state — no Google Docs / Office 365)
- Share access with **instructor AND TA**
- **Consolidated team documents**  
  (one requirements doc, one test plan, etc. — no individual reports)
- **Tag the repository** for each deliverable (`ID1`, `ID2`, `ID3`, `ID4`, `ID5`)
- **Main / master branch only**  
  (grading ignores other branches)
- **Indicate changes** from previous deliverables in updated documents
- **Activity logs required**  
  (per-person estimated vs actual hours + team totals)
- **CI must pass** for IDs 1–5 at marking time

Each deliverable PDF includes a **“Changes Since Previous ID”** section.

**Full Syllabus:**  
[CMPT 371 Syllabus PDF](./CMPT-371-Syllabus-T2-2025-2026-v1.pdf)
</details>

---

<details>
<summary><strong>Policies</strong></summary>

**Key Policies**
- **GenAI:** Only MS Copilot (class account); all usage must be documented
- **Reviews:** Minimum **1 peer review + 1 formal inspection per ID**
- **Submission:** Single URL → PDFs only (shared with instructor + TA)

**Full Syllabus:**  
[CMPT 371 Syllabus PDF](./CMPT-371-Syllabus-T2-2025-2026-v1.pdf)
</details>

---

<details>
<summary><strong>Important Syllabus Links</strong></summary>

**Planning & Process**
- Planning Poker: https://planningpokeronline.com  
- Backlog Grooming: https://www.productplan.com/glossary/backlog-grooming/  
- Agile Retrospectives: https://www.teamretro.com/retrospectives/agile-retrospective  

**Testing & CI**
- Test-Driven PR Review: https://hackernoon.com/test-driven-code-review-3f05f6cee400  
- E2E Testing Guide: https://www.rainforestqa.com/blog/when-to-run-e2e-tests  
- Smoke Testing: https://medium.com/caselab/smoke-testing-how-to-deal-with-8cc0a2f2cee5  
- GitHub Actions Scheduling:  
  https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs  

**Project Setup**
- Choose a License: https://choosealicense.com
</details>

---


## How to Review a Pull Request

- make sure the Pull Request has the appropriate ID tag
- make sure that there are no merge conflicts, if there are the writer should merge the ID branch (ex. "Development") into their branch
- look at the "Files changed" tab and review all code files. There will be automatically generated files like ".meta" that can be looked at briefly but can be assumed to be correct if the code is correct. So focus on .cs files, .jsons that are human written, and check that folder structure is being respected
- comment on the files which will start a "review"
- make sure that informal/formal specifications of methods (pre-conditions, post-conditions + return values) and classes (invariants, history properties, algebraic properties)
- make sure that comments are sufficient and code is readable (obscure parts can be refactored or commented)
- make sure that there are no loose ends (stubs that are forgotten, TODOs)
- make sure that any visual components are functional (test locally / request video + photo)
- make sure that test coverage is sensible (at least 3 per feature)
- make sure that multi-level logging is being used (Debug.Log / Debug.Warning / Debug.Error)
- make sure that semantic versioning && changelog is updated
   + review all code files 


*Last updated: Jan 27, 2026*

