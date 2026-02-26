# Current State of System

### Main hub

The core user facing component in our project is the main hub.

Unity packages such as the XR Device Simulator, XR Device Controller and XR Interaction Toolkit Starter Assets were installed and utilized.

- The XR Device Simulator was added to scene hierarchy to help simulate VR headset and controller movement plus interactions to test gameplay on computer with keyboard and mouse inputs
- The XR Device Controller was used to manage the actual VR hardware input (e.g., head tracking and controller movements and interactions).
- The Starter Assets package provided pre-configured locomotion systems and prefabs (such as XR Origin VR camera to track player movements within the game) that have pre-configured interaction scripts attached to them already.

In this scene, the player is transported in the middle of the room with an upfront view of a spinning, interactive 3D brain model. Along the curved wall are six portals, each a different colour corresponding to a specific brain region.

Though not integrated yet (we have a door module that handles player teleportation across scenes to be integrated in ID3), when the player interacts with a portal, they are to be teleported from the main hub scene to the scene representing that brain region. The same way goes for when the player 'clicks' on a brain region, they are also to be teleported to another scene representing that brain region.


https://github.com/user-attachments/assets/eca1f98b-1c16-4fb0-a270-5263957ce1fc


The video shown below shows the ScaleOnHover System implemented on the 3D brain model where each region of the brain scales up by 1.25 times its size on player hover.

https://github.com/user-attachments/assets/fc8db4ab-ed51-4953-a966-cf24af67142e



This hub will eventually support the tooltip functionality currently in
development for ID3 where hovering on sections of the brain will allow
information to be given to the user. <br>

<img width="85%" height="auto" alt="image" src="https://github.com/user-attachments/assets/305cc073-4210-4670-9709-ff553a5da4df" />

Development on functionality for changing scenes through doors is complete, but has yet to be fully integrated with our main hub.

Here is a sample video from one of the headsets

https://github.com/user-attachments/assets/ca09bbbd-9eb8-4f72-abfd-dc46cb860450

# Current Roles and Responsibilities

### Development Team

- Antoinette Rubia (mar092)
  - Anish Bhagat (cyn482)
  - John Thoms (gvr812)
  - Leif Benson (xpr548)
  - Logan Fossenier (hzv143)

### Test Team

- Derek Wassill (ygi418)
  - Charles Gamboa (kgv201)
  - Connor Hamelin (crh082)
  - Joseph Obeng (yui253)
  - Purity Ochang (axb736)
  - Reynan Jr. Castro (rnc947)

#### Project Manager

- Logan Loopkey (lol699)

#### Build Master

- Purity Ochang (axb736)

#### Risk Manager

- Logan Fossenier (hzv143)

## Shadowing

**Dev Team Lead:** Logan Fossenier (hzv143)\
**Test Team Lead:** Charles Gamboa (kgv201)\
**Build Master:** Connor Hamelin (crh082)\
**Risk Manager:** Joseph Obeng (yui253)\
**Project Manager:** Reynan Jr. Castro (rnc947)

## PaiR Programming Pairs

- Antoinette - Derek
- Logan F - Charles
- John - Purity
- Anish - Joseph / Reynan Jr.
- Leif - Connor


# ID1 Retrospective

**What went well?**
What went well for us in ID1 was the contribution and ambition from our members. We
have consistently held meetings twice a week (Tuesdays and Thursdays) and we have on
average 10 or 12 members show up every time. Those are great numbers that we are very
proud of, and we think this is important for our success in this course. As well, we have had great
communication with our Stakeholder. Expectations are clear, and
tasks/concerns/timelines are all transparent and well known amongst both parties. Also, our
team has done a great job treating one another with respect and working well as a team. Lastly, our team did a great job powering through and getting a lot of work
done despite not achieving perfect completion.

**What went less well?**
Though team communication and engagement were good, it could have been better. There
are a couple members who we would like to see more efforts from, and we will see how that pans out in
the next deliverable. We worked very last minute and struggled to get things done sooner
rather than later. Unavailabilty and this late start led to a lot of cramming and we left a lot on the table incomplete. Overall, we underestimated the project demands, expectations, and what
completeness would entail.

**What do we want to try next?**
We want to try doing daily standups to make sure everybody is involved consistently. We're not going to be super strict on check-in content, but it will make sure people are keeping the group updated with what they are working on. This is also good for keeping
people accountable. Further we would like to get feedback from our primary stakeholder to know what
they think of our progress at the end of ID2.

**What puzzles us?**
The big thing puzzling us at this point is the new tech stack. This has caused
plenty of initial hiccups and time sinks. Having to learn new things has delayed our progress, but the learning is welcome. These are surmountable hiccups and we are ready to tackle for the next ID.

# Tech Stack

The biggest things to be aware of are:

- we are developing in the Unity 2022 LTS version
- our packages are almost entirely the XR suite for (out of the box) AR/VR functionality
- multi level logging is Unity's Debug.Log (Error/Warning)
- mocking is NSubstitute
- CI/CD is provided by GameCI

<img width="85%" height="auto"  alt="techstack" src="https://github.com/user-attachments/assets/2faa0feb-f310-4d14-bbf1-a5385f16588b" /><br>
[Tech Stack.pdf](https://github.com/user-attachments/files/25535833/Tech.Stack.pdf)

# Communication with Stakeholder

### In person

**Date:** February 11th, 2026\
**Time:** 10:00am-11:00am\
**Location:** In person @ Murray Library\
**Attendees:** Dr. Soo Kim, Logan Loopkey

**Major Items Discussed:**

We met so I could grab the VR headset from Soo and be able to discuss the project in person. Our discussion mostly consisted of what our overall vision and plan with the project is and we discussed the functional requirements that need to be met for this to happen. I presented our plan and goals with the stakeholder for this sprint, the next, and the overall completion. We also discussed availability during the break and planned everything we needed prior to it. We ensured we were set up and addressed all major concerns but would still be able to reach out if need be. There were no functional requirements that were needing to be changed at that time, but the procedure of how to do propose any changes was shared. We further discussed the future of their project beyond our involvement and what that would look like and entail. We also discussed any questions we had such as license, and we are going with MIT. Soo is hopeful of expanding on this project and having other parts of the body be explored the same way we are doing with the brain. She is hopeful to use this project as an example and help future groups to get inspiration and learn from. We discussed proper use and care of the headset, and using proper documentation if any other members are going to be needing to borrow it. We fortunately had a moment to discuss with one another what brought each other to be in the positions we are in and was nice to get to know the stakeholders desires, motivations, and involvement with the overall project allowing me to gain a strong grasp of what the stakeholder is truly looking for.

### Remote

**Date:** Continuous every Tuesday and other times if needed
**Time:** asynchronous\
**Location:** Remote Via Email\
**Attendees:** Dr. Soo Kim, Logan Loopkey

**Major Items Discussed:**

Soo and I have continously been in contact with one another discussing the project and giving updates. I also send her updates every Tuesday discussing where we are at, when and where we plan to be for the next sprint, and how this looks for the scope of our overall project. We also discuss any questions or concerns we have and ensure that one another is always in the loop and that all concerns are addressed.

# Feedback from Osgood

### Concerns from Osgood to Address

This document contains the concerns furnished by Professor Osgood.

[Osgood_Feedback_ID1.pdf](https://github.com/user-attachments/files/25429703/Osgood_Feedback_ID1.pdf)

### Addressed Concerns

This document contains short explainers that briefly state how/where/why/what (we) adress(es) the concerns, one by one.

[Addressed_Osgood_Concerns.pdf](https://github.com/user-attachments/files/25564053/Addressed_Osgood_Concerns.pdf)

# Requirements

## Overall Project Requirements

### Functional Requirements

|        |                                                                                                                                                                                                                          |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| FR-001 | As a 14–18-year-old user, I should be able to interact and explore a physical brain that is appropriate to my age so that I can gain positive benefit by visually interacting with components I am learning about        |
| FR-002 | As a 14–18-year-old user, I should be able to learn something that either I don’t know already or isn’t too complex for my age so that I can benefit academically from the game                                          |
| FR-003 | As a user, I should be able to physically interact with the VR Brain world beyond using non-VR controllers so that the game differentiates itself and leverages the advantage VR operations can give                     |
| FR-004 | As a user playing the game, I want to be able to have a main hub that I can see the brain in and navigate to any part I want so I don’t have to go through obstacles to navigate to parts of the brain I want to explore |
| FR-005 | As a portal, when the player interacts with me, I want transport the player to another scene                                                                                                                             |
| FR-006 | As a user, I want colours and theming to enhance memory to recollect information about the brain                                                                                                                         |
| FR-007 | As a user, I want to have the brain incorporated into every room to instantly go to the ‘central hub’ such that other games are easily accessible                                                                        |
| FR-008 | As a scene, I want the user to be able to retain immersion while playing the game by not allowing clipping through walls, minigames, objects, etc                                                                        |
| FR-009 | As a user, I want audio feedback when interacting with the objects inside the game so it's more immersive                                                                                                                |
| FR-010 | As a user, I want fun facts about parts of the brain during scene transitions so that the wait time is not boring and I’m learning quick tidbits                                                                         |

### Non – Functional

|         |                                                                    |
| ------- | ------------------------------------------------------------------ |
| NFR-001 | The game must run natively (no tethered setup to another computer) |
| NFR-002 | The maximum storage space for this game (TBD)                      |
| MFR-003 | The game must deliver Educational Content (needs tweaking)         |
| NFR-004 | Game load within 5 seconds – no noticeable loadings                |
| NFR-005 | Less than 5 second animation in between scene transitions          |
| NFR-006 | There must be accessibility for motion sickness                    |
| NFR-007 | Minigame duration must not take longer than 5 mins                 |
| NFR-008 | Minigame resets after player exits scene                           |
| NFR-009 | Minigame should be continuous when steps away from it temporarily  |
| NFR-010 | UI displays must be readable within 1m distance                    |

### ID2 Sprint Requirements

-> doc here

# Reports and Reviews

### Inspection Reports

-> doc here

### Peer Reviews

-> doc here

# Risk Management

### Top 10 Risk Document

-> doc here

### Risk Mitigation Plan

### Something else here I am forgetting

# Requirements Change Control Process

### Approval Workflow: 

1. Product Owner reviews and assigns impact level (Low/Med/High).

   - if change internal then member proposing change assigns 

2. Team assesses in daily standup or refinement. 

3. Decision: Approved (add to backlog), Rejected (with reason), Deferred. 

4. Log all in shared tracker; notify stakeholders. 

Rules: 

- Pre-sprint: Free reprioritization. 
- Mid-sprint: Only if critical and equivalent swap available.​ 

### Change Request Form

|                      |                     |
| -------------------- | ------------------- |
| Change ID            | ie. CR-001          |
| Requestor            |                     |
| Date                 |                     |
| Description          |                     |
| Impact               | ie. scope, timeline |
| Justification        |                     |
| Proposed Sprint      |                     |
| Team Approval        |                     |
| Stakeholder Sign-Off |                     |

[Requirements_Change_Log.pdf](https://github.com/user-attachments/files/25535319/Requirements_Change_Log.pdf)

# Planning Poker

The team used Planning Poker to estimate the complexity of issues and break down tasks that were too large or unclear. This helped ensure no issue was overly complex and reduced the risk of future setbacks. Since most of the group was unfamiliar with the type of project, this process was especially valuable in refining our initial scope and clarifying expectations.

We met in person for over an hour and a half to complete the session, discussing each issue in detail. After voting, we addressed any outlier votes, allowed team members to explain their reasoning, and then revoted. The final estimates reflect this renegotiation process. We broke down all tasks until they were no larger than approximately a 5 on the Fibonacci scale, which we used for scoring.

Our session was derailed when the online Planning Poker tool that was in the syllabus hit a paywall, causing us to lose some earlier data. However, we continued the process, and then ran in to the same issue. We then reconstructed our decisions through discussion and finalized the refined tasks on our GitHub Kanban board. Overall, the session was highly productive and will be repeated throughout the project. We have decided to attempt using [Free Planning Poker | Quick & Easy Estimates](https://free-planning-poker.com/) and if that does not work out, we will try another alternative in person such as using cards.

# Group Logs

### Meeting Log

[Meeting_Log_ID2.pdf](https://github.com/user-attachments/files/25537563/Meeting_Log_ID2.pdf)

### Activity Log

-> doc here

### AI Use Log

-> doc here

# Team Knowledge Sharing

The team made a better effort in documenting findings and sharing knowledge. We did a couple team meetings in which the only objective was a team learning activity, and did some learning activities during regular meetings when the time was right. The team has continued to use the Discord chat for more immediate concerns that are easy to address in such format. We also continue to take advantage of sharing important links in our #important-links text channel and continuously helping one another out when one has a concern. We have made some documentation for consistent concerns, and as well the documentation to our knowledge sharing meetings
below.

[Team_Knowledge_Sharing.pdf](https://github.com/user-attachments/files/25537322/Team_Knowledge_Sharing.pdf)

[Dev-Team-‐-Writing-and-Unit-Testing-an-MVC-Feature.html](https://github.com/user-attachments/files/25561179/Dev-Team-.-Writing-and-Unit-Testing-an-MVC-Feature.html)

[Dev_Team_Handoff.pdf](https://github.com/user-attachments/files/25561977/Dev_Team_Handoff.pdf)

[Test_Team_Handoff.pdf](https://github.com/user-attachments/files/25561978/Test_Team_Handoff.pdf)

### How To Review A Pull Request Team Procedures

- make sure the Pull Request has the appropriate ID tag
- make sure that there are no merge conflicts, if there are the writer should merge the ID branch (ex. "Development") into their branch
- look at the "Files changed" tab and review all code files. There will be automatically generated files like ".meta" that can be looked at briefly but - can be assumed to be correct if the code is correct. So focus on .cs files, .jsons that are human written, and check that folder structure is being respected
- comment on the files which will start a "review"
- make sure that informal/formal specifications of methods (pre-conditions, post-conditions + return values) and classes (invariants, history properties, algebraic properties)
- make sure that comments are sufficient and code is readable (obscure parts can be refactored or commented)
- make sure that there are no loose ends (stubs that are forgotten, TODOs)
- make sure that any visual components are functional (test locally / request video + photo)
- make sure that test coverage is sensible (at least 3 per feature)
- make sure that multi-level logging is being used (Debug.Log / Debug.Warning / Debug.Error)
- make sure that semantic versioning && changelog is updated

# ID3 Plans

[ID3 Plan Table.pdf](https://github.com/user-attachments/files/25537974/ID3.Plan.Table.pdf)

<img width="558" height="386" alt="Screenshot 2026-02-24 134806" src="https://github.com/user-attachments/assets/93211d57-67fc-45b8-908c-b1673255a36f" />

<img width="558" height="386" alt="Screenshot 2026-02-24 134424" src="https://github.com/user-attachments/assets/e5da60e0-77e8-4bbe-83c9-3be3ec7cf171" />

<img width="558" height="386" alt="Screenshot 2026-02-25 002614" src="https://github.com/user-attachments/assets/d4c50dbd-fcd7-4ddd-a495-c30d87471766" />

### ID3 Accountable Positions and Responsibilities

### Development Team

- Charles Gamboa (kgv201)

  - Derek Wassill (ygi418)
  - Connor Hamelin (crh082)
  - Joseph Obeng (yui253)
  - Purity Ochang (axb736)
  - Reynan Jr. Castro (rnc947)

### Test Team

- John Thoms (gvr812)​

  - Anish Bhagat (cyn482)​
  - Antoinette Rubia (mar092)​
  - Leif Benson (xpr548)​
  - Logan Fossenier (hzv143)​

#### Project Manager

- Logan Loopkey (lol699)

#### Build Master

- Purity Ochang (axb736)

#### Risk Manager

- Logan Fossenier (hzv143)

### ID3 Pair Programming Pairs

- Charles(Lead) <-> John(Lead)
- Derek <-> Anish
- Purity <-> Antoinette
- Joseph <-> Logan F
- Reynan Jr. / Connor <-> Leif

### ID3 Meeting and Pair Programming Times

**Pair Programming Times​**

- February 26th, 4:00pm-5:00pm​

- March 3rd, 5:00pm-630pm​

- March 5th, 4:00pm-5:00pm​

**Team Meetings:** ​

- February 26th 5:00pm-6:30pm​

- March 3rd 4:00pm-5:00pm (lab time)​

- March 5th 5:00pm-6:30pm

### ID3 Deadlines

- Feature Freeze: March 5th @ 6pm to ensure enough time for reviews and merge conflicts
- ID3 Deadline: March 8th @ 1159pm

**Organize and perform a bug party for social testing**

## ID3 Mini Milestones

|        |                                                                                                                                                                                                            |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MM-001 | Planning poker with group at first meeting of ID3 to go through requirements and issues to negotiate complexity and restructure any issues needed                                                          |
| MM-002 | Resolve merge conflict PR #50 script templates. Logan F, Charles, and Leif will resolve and merge into development then main                                                                               |
| MM-003 | Resolve other PR’s that did not make the feature freeze and are ready waiting to go for Wednesday's deadline for ID2 to pass                                                                               |
| MM-004 | Reorganize folders involving editmode, playmode, and controllers folder to ensure navigation ease and overall project cleanliness to avoid blunders                                                        |
| MM-005 | Clean up asmdefs files for each test file to make sure they all in one testfile                                                                                                                            |
| MM-006 | Complete 3 peer reviews in the first week of ID3 to ensure members are on the right track and having their work reviewed                                                                                   |
| MM-007 | Walk through role responsibilities with shadows to ensure all shadows are prepared in the case of an emergency or any role changes                                                                         |
| MM-008 | Delete all branches from previous ID to ensure a clean slate and that all members are starting from the right point                                                                                        |
| MM-009 | Clean up Issue board and start fresh for ID3. Move any necessary issues that did not make it on ID2 to ID3 milestone and close any duplicates                                                              |
| MM-010 | Walk through ID2 hand-in as a group to see missed artifacts and hold members accountable for those who have not been participating. Then use this to plan ID3 and what the team needs to do moving forward |
