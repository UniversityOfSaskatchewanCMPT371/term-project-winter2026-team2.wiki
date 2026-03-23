Here is a list of every file in our hand-in so you can download all from one
place and not miss any. Note that each file will also appear later in the Wiki
in a more sensible location (appearing next to related material) and note too
that the order of appearance is the same for each.

- [document 1](google.com)
- [ID4 Meeting Log.pdf](https://github.com/user-attachments/files/26169297/ID4.Meeting.Log.pdf)

# Guide for Professor Osgood + Lauressa to Our PRs

This section suggests how to review our PRs for the most user comfort. This PDF
briefly describes all the PRs from this ID, so that you can choose the ones
that will give the most value when reading.

$${\color{red}TODO}$$
ADD PDF

It also has 2 suggested PRs [#173](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team2/pull/173/changes?file-filters%5B%5D=.cs&file-filters%5B%5D=.feature&file-filters%5B%5D=.md&file-filters%5B%5D=No+extension&file-filters%5B%5D=.asmdef&file-filters%5B%5D=.dll) and [#185](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team2/pull/185/changes).

The following is copy-able and you should attach it at the end of the PR URL
in your browser to add these filters (GitHub does not support us writing
custom default filters for the repo) The reason why you should add these
filters is to sort through all the nonsense Unity tacks on.

```
?file-filters%5B%5D=.cs&file-filters%5B%5D=.feature&file-filters%5B%5D=.md&file-filters%5B%5D=No+extension&file-filters%5B%5D=.asmdef&file-filters%5B%5D=.dll
```

HOWEVER to inconvenience this process, perhaps ironically though, the largest
PRs with the message

`Single file mode
Due to the size of this pull request, only one file can be shown at a time. To view all files in a single page, try a new experimental mode.`

Have (in addition to the usual `../changes`) the following

`.../changes#diff-5053a6bbca1160a4cc2f333a06e147254642273b43ed2c117d11c551ddb98c1f`

at the end of the URL (so that you only see one file at a time). Copy and
paste the filter line IMMEDIATELY before the `#diff` and after `changes`.

# Accountable Roles and Responsibilities

For the accountable positions (Project Manager, Build Master, Risk Manager,
Dev Team Lead, Test Team Lead) you may find the respective shadow position
listed **_italicized_** beneath the accountable individual.

### Project Manager

- Logan Loopkey (lol699) <br>
  _Charles Gamboa (kgv201)_

### Build Master

- Purity Ochang (axb736) <br>
  _Derek Wassill (ygi418)_

### Risk Manager

- Logan Fossenier (hzv143) <br>
  _Leif Benson (xpr548)_

## Development Team

- **Lead** Logan Fossenier (hzv143) <br>
  _John Thoms (gvr812)_
  - Antoinette Rubia (mar092)
  - Charles Gamboa (kgv201)
  - John Thoms (gvr812)
  - Leif Benson (xpr548)
  - Purity Ochang (axb736)
  - Reynan Jr. Castro (rnc947)

## Test Team

- **Lead** Connor Hamelin (crh082) <br>
  _Derek Wassill (ygi418)_
  - Anish Bhagat (cyn482) (manual tester)
  - Derek Wassill (ygi418)
  - Joseph Obeng (yui253) (manual tester)

## Buddy Programming Pairs

Dev Test

- Logan F (Lead) ⇄ Connor (Lead)
- Joseph ⇄ Anish
- Purity ⇄ Antoinette
- Connor ⇄ Leif, Reynan Jr, Logan F
- John ⇄ Logan F
- Charles ⇄ Antoinette, Leif, John Logan F, Reynan Jr

# Group Logs

### AI Use Log

$${\color{red}TODO}$$
ADD PDF

### Activity Log

$${\color{red}TODO}$$
ADD ACTIVITY LOG and TOTAL PROJECT CONTRIBUTION

### Other Logs

$${\color{red}TODO}$$
ADD TEAM KNOWLEDGE SHARING / MEETING LOG / OSGOOD CONCERNS / ETC

[How to Use ToolTips.pdf](https://github.com/user-attachments/files/26170456/How.to.Use.ToolTips.pdf)

#### Meeting Log

[ID4 Meeting Log.pdf](https://github.com/user-attachments/files/26169295/ID4.Meeting.Log.pdf)

# Testing

## Manual Testing

$${\color{red}TODO}$$
ADD MANUAL TESTING DOC

## Property Based Testing

$${\color{red}TODO}$$
CONNOR ADD SECTION

## System Tests

$${\color{red}TODO}$$
CONNOR ADD SECTION

## Test Matrix

$${\color{red}TODO}$$
ADD TEST MATRIX

## Test Results

$${\color{red}TODO}$$
ADD DOCUMENT DESCRIBING TEST RUNS

### Test Strategy

$${\color{red}TODO}$$
ADD TEST STRATEGY (unchanged)

# State of the system

$${\color{red}TODO}$$
WRITE ABOUT OUR CURRENT STATE

#### Carryover Work to ID5

$${\color{red}TODO}$$
WRITE ABOUT OUR OPEN PRs

### Frontal Lobe Logic Minigame

$${\color{red}TODO}$$
ADD CONTENT TO THIS SECTION

### Informational Tooltips on Hover

- Fully implemented ToolTip system (MVC pattern) that displays text when the left controller hovers over an interactable object.

- ToolTips are positioned slightly below the center of the screen and always face the camera (the player).

- Only one ToolTIp is visible at a time; switching between objects hides the previous one automatically and only shows the ToolTip of the current object being hovered.

- A How To Guide has been created so that anyone can populate the game with educational content delivery.


### Brain Region Animation Change and Hovering Fixes

$${\color{red}TODO}$$
ADD CONTENT TO THIS SECTION

### Player Teleportation (doors + rig persistence + lobe rooms)

$${\color{red}TODO}$$
ADD CONTENT TO THIS SECTION

### Buildable Project

$${\color{red}TODO}$$
ADD CONTENT TO THIS SECTION

### Inheritable Base Classes

These abstract classes are used as the foundation of our implementation following the MVC architecture. They accomplish handling layer to layer communication and mocking, specifically for View and Controller layers. Inheriting from these classes allows you to go straight to implementation without dealing with resolving and validating layer references. Which boosts our development efficiency and code testability.

We have adapted custom script templates for each MVC layer to enforce its use going forward.

### Tech Stack

This (unchanged) document from Charles' illustrating our tech stack with an
example from the project

$${\color{red}TODO}$$
ADD PDF

$${\color{red}TODO}$$
FOSS CREATE A DOCUMENT ABOUT YOUR TECH STACK SECTION

# Software Quality Measures

## Formal Specification Example

A basic attempt at defining formal specifications in the codebase was made
in the mvc components of the DoorModule.
These use .NET code contracts.

Pre-conditions are defined with
```cs
Contract.Requires();
```
and post-conditions defined with
```cs
Contract.Ensures();
```

These are for the most part direct translations of the already present informal specifications
- Note that these aren't actually executed during the runtime of the game - this has something to do with Unity's compilation pipeline differing from that of regular C# programs. These are included simply as an attempt at defining them in some small way as requested.

[Door Controller](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team2/blob/main/VRGame/Assets/Scripts/Door/DoorController.cs)

[Door Model](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team2/blob/main/VRGame/Assets/Scripts/Door/DoorModel.cs)

[Door View](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-winter2026-team2/blob/main/VRGame/Assets/Scripts/Door/IDoorView.cs)


## Test Hooks / Multi-level logging / Mocking / Pre+Post Conditions / Assertions

$${\color{red}TODO}$$
FOSS ADD BRIEF PDF (unchanged)

# Communication with Stakeholder

**Date:** Monday, March 16th\
**Time:** 4:30pm - 6:00pm\
**Location:** IN PERSON\
**Attendees:** Dr. Soo Kim, Dr. Stacey Lovo, Logan Loopkey

### Major Items Discussed:

- Dr. Stacey Lovo's first time being able to attend our meetings so got her up to date.
- Discussed and presented changes made since last meeting
  - Frontal Lobe room completion
  - Occipital Lobe room completion
  - Temporal Lobe room completion
  - Parietal Lobe room completion
  - Cerebrum room completion
  - Progress on lobe games
  - ToolTips inclusion
- Member being chosen to work on project with Whitecap as summer gig
- Indigenous content inclusion
- Game specifics and releveance to brain regions
- Accuracy of brain content
- Target audience with age ensuring is meeting expectations
- Rest of project plans
- In person meeting for stakeholders to be presented the project by the group

### Decisions Made

- Dr. Lovo and Dr. Kim will come in person March 26th at 4pm to the Spinks Lab and the team will present our project and progress for them. They will give any last minute recommendations and discuss the future of this project
- A potential opening for a chosen team member to continue and complete this project for Whitecap reserve
- Outlines are solid, Temporal lobe game (match the sound) needs to be modified to be more engaging.
- Cerebellum will not be complete this project but will be documented for someone to continue on it after completion of semester.
- Brain Stem will also not be completed this project but will be documented for someone to continue on it after completion of semester.
- Indigenous content to be set up where it can be included in tooltips.
- Inclusion of Indigenous phrases and words will be a post semester thing as including Whitecap reserve in that would be beneficial but unlikely to be done before end of term.

# ID3 Retrospective

Here is our retrospective of ID3 that we held in person at the start of ID4.

### What went well?

Our team made amazing progress with not only presentable completed work, but with important team concepts and practices in software management such as prioritizing team knowledge sharing and standardizing structures and practices to ensure all team members are capable of performing such tasks themselves or reviewing such as PRs. Our PR's have improved though have since found solutions to improve them even more and make them less daunting by separating assets. Our team continued to do a fantastic job with communication, respect towards one another, and most importantly accountability. These are simple overlooked team concepts that through stress and efforts have continued to ensure is above all. Our team also did an awesome job with being attentive and present for lectures, meetings, tutorials, and feedback from Osgood meetings. This has made relaying messages and information to all members extremely easy and has shown how keen and involved our members have been throughout the entire term.

### What went less well?

Our team could have done better with handling PR's (as discussed with Osgood) to further separate the PRs to make them less daunting and more realistic to review. Though making improvements, this is still something that needs to be addressed for ID4. Our team also slipped this ID with filling out the AI log and ensuring that is being properly reviewed and individuals held responsible. We had some concerns with AI usage which has since been discussed, dealt with, and is fully behind us and does not deserve more light. As well, we had a concern with two individuals in the group which also was discussed and dealt with Osgood in person, and is since behind us and the individuals have made substantial improvement so this also does not deserve more light as it is a done dealt with issue.

### What do we want to try next?

We want to try problem solving and putting members in positions where they can strive and comfortably contribute and not effect other members. We want to try shaking team role and responsibilities up to adapt to members. We want to try designated manual testing specific roles to encourage members who may be contributing less to have a role that is more engaging and will encourage such members to want to get involved more, get a better understanding of where we are at, and to hopefully gain strong interest in the project to kindle more self drive and motivation to be involved. We also want to try modifying our meeting times and structure by winding back on the daily notes and chores, and spend more of that time as work periods and buddy programming. In person time is valuable and is far more efficient than chasing one another down remotely.

### What puzzles us?

We are having a tough time with navigating the ToolTips and ensuring there is no collisions with the tooltips and its environment. We have underestimated the challeneges of small tasks such as this when planning the scope of this project which is also a part of the learning in this project. We have also been puzzled on the physics and teleportation logic to gracefuly go from scene to scene without any hiccups. These are pretzel brain challenges that though difficult, our team is keen to make happen.

# Planning Poker

$${\color{red}TODO}$$
FOSS WRITE SECTION

# Inspections and Peer Reviews

$${\color{red}TODO}$$
ADD INSPECTIONS AND PEER REVIEWS

# ID4 Plans

### Test Team

$${\color{red}TODO}$$
CONNOR

### Dev Team

$${\color{red}TODO}$$
FOSS

# Risk Document

$${\color{red}TODO}$$
FOSS PDF

### Risks Realized

$${\color{red}TODO}$$
FOSS

### Risks Mitigated

$${\color{red}TODO}$$
FOSS

# CI/CD

$${\color{red}TODO}$$
FOSS

# Backlog Grooming

$${\color{red}TODO}$$
WRITE BLURB

# Requirements

## Functional Requirements

$${\color{red}TODO}$$
ADD FUNCTIONAL REQUIREMENTS

## Non-Functional Requirements

# ID5 Mini Milestones

$${\color{red}TODO}$$
ADD SECTION

$${\color{red}TODO}$$
ADD NONFUNCTIONAL REQUIREMENTS
