# Team 2 - VR Brain Adventure Game for Indigenous Youth

## Overview

This wiki contains all of our hand-ins, development process documentation, and
our repo hand-off documentation. For a high-level overview of the project and
its state we are putting that in the README.md to stay DRY.

#### Team Members

- Anish Bhagat
- Antoinette Rubia
- Charles Gamboa
- Connor Hamelin
- Derek Wassill
- John Thoms
- Joseph Obeng
- Leif Benson
- Logan Fossenier
- Logan Loopkey
- Purity Ochang
- Reynan Jr. Castro

#### Stakeholders

- Dr. Soo Kim, School of Rehabilitation Science (soo.kim@usask.ca), primary
  contact for ongoing guidance during project
- Dr. Stacey Lovo, School of Rehabilitation Science
- Whitecap Dakota First Nation Community

## Deliverables

- **[ID0](ID1)** – Infrastructure Presentation (Jan 22, 0%)
- **[ID1](ID1)** – Increment 1 (Feb 1, 7%)
- **[ID2](ID2)** – Increment 2 (Feb 25, 7%)
- **[ID3](ID3)** – Increment 3 (Mar 8, 7%)
- **[ID4](ID4)** – Increment 4 (Mar 22, 7%)
- **[ID5](ID5)** + Post-Mortem (Apr 7, 15%)

Requirements, Policies and Important Links

## Presentations

ID1 - [ID1 Presentation.pdf](https://github.com/user-attachments/files/25590645/ID1.Presentation.pdf)

ID2 - [ID2.Presentation (1).pdf](https://github.com/user-attachments/files/25590647/ID2.Presentation.1.pdf)

ID4 - [ID4 Presentation (1).pdf](https://github.com/user-attachments/files/26226181/ID4.Presentation.1.pdf)

ID 5 - [ID5 - Presentation.pdf](https://github.com/user-attachments/files/26553668/ID5.-.Presentation.pdf)


## Important Reminders

#### Git Usage

- Gitflow workflow to a feature branch and then an ID branch
- No squash merges
- Minimum **3 tests at code commit**
- 2 accepted reviews for each Pull Request

#### Deliverable Submission

- **Feature freeze 3 days before due date** (−5% per violation)
- All deliverable artifacts at a **single URL** (the ID page)
- Only frozen state documents (such as .pdf)
- Share access with Professor Osgood and Lauressa
- One file for each required doc (no individual reports)
- **Tag the repository** for each deliverable (`ID1`, `ID2`, `ID3`, `ID4`, `ID5`)
- All needs to be in main
- Indicate changes from previous deliverables in updated .pdfs
- CI must pass for IDs 1–5 at marking time
- At least 1 formal inspection per ID
- Populated AI Log from MS Copilot

#### How to Review a Pull Request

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
