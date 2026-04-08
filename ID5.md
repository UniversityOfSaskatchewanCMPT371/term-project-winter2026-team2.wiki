_**"incremental deliverable 5 is similar to that for incremental deliverables
2-4 in contents, except that no summary of work to be accomplished prior to the
next milestone is included. Incremental deliverable 5 should, however, include
detailed discussion of the lessons learned from the project."**_

# Accountable Roles and Responsibilities

For the accountable positions (Project Manager, Build Master, Risk Manager,
Dev Team Lead, Test Team Lead) you may find the respective shadow position
listed **_italicized_** beneath the accountable individual.

### Project Manager

- Logan Loopkey (lol699) <br>
  _Logan Fossenier (hzv143)_

### Build Master

- Purity Ochang (axb736) <br>
  _Leif Benson (xpr548)_

### Risk Manager

- Logan Fossenier (hzv143) <br>
  _Logan Loopkey (lol699)_

## Development Team

- **Lead** Derek Wassill (ygi418) <br>
  _Antoinette Rubia (mar092)_

  - Antoinette Rubia (mar092)
  - Connor Hamelin (crh082)
  - Leif Benson (xpr548)

## Test Team

- **Lead** John Thoms (gvr812) <br>
  _Charles Gamboa (kgv201)_

  - Charles Gamboa (kgv201)
  - Anish Bhagat (cyn482)
  - Joseph Obeng (yui253)
  - Purity Ochang (axb736)
  - Reynan Jr. Castro (rnc947)
  - Logan Fossenier (hzv143) <br>

## Buddy Programming Pairs

- Antoinette ⇄ Charles
- Logan F ⇄ John, Derek
- Leif ⇄ Connor
- Anish ⇄ Joseph
- Reynan Jr ⇄ Purity

# Group Logs

### AI Use Log

[ID5 - AI Log.pdf](https://github.com/user-attachments/files/26558207/ID5.-.AI.Log.pdf)

### Activity Log

[ID5 Activity Log.pdf](https://github.com/user-attachments/files/26559028/ID5.Activity.Log.pdf)

[Overall Project Activity Log.pdf](https://github.com/user-attachments/files/26559034/Overall.Project.Activity.Log.pdf)



### Meeting Log

[ID5 Meeting Log.pdf](https://github.com/user-attachments/files/26552304/ID5.Meeting.Log.pdf)

### Addressed Osgood Concerns

[ID5 Addressed Feedback From Osgood.pdf](https://github.com/user-attachments/files/26557568/ID5.Addressed.Feedback.From.Osgood.pdf)

### Knowledge Sharing Docs
Updated:
[ToolTips_Tutorial.pdf](https://github.com/user-attachments/files/26557922/How.to.Use.ToolTips.pdf)


# Quality Assurance

#### Test Matrix


[VR_Brain_Game_Test_Matrix.xlsx](https://github.com/user-attachments/files/26558986/VR_Brain_Game_Test_Matrix.xlsx)


#### Test Results

[test_output.xlsx](https://github.com/user-attachments/files/26558963/test_output.xlsx)


#### Test Strategy

[ID4.Test.Strategy.pdf](https://github.com/user-attachments/files/26559073/ID4.Test.Strategy.pdf) <br>
_(unchanged)_

## Manual Testing

[VR manual testing.pdf](https://github.com/user-attachments/files/26558439/VR.manual.testing.pdf)

[XR manual testing.pdf](https://github.com/user-attachments/files/26559133/XR.manual.testing.pdf)


## Automated Testing

### Property Based Testing

This ID we extended our property test usage, with more FsCheck appearing. This
is from John's PR #238.

<img width="338" height="468" alt="image" src="https://github.com/user-attachments/assets/3f51ff25-8bcf-497a-a312-1fd6c93d0c33" />

### System Tests

More research was done in regards to automated system testing, but still no viable options were found. We stuck with our plan of using Unity's PlayMode Tests to simulate the user performing multiple actions within the game. These tests run automatically with the rest of our automated tests.

For ID5, we have created a system test for part of Block Builder Minigame components. Particularly the SpawnButton and BlockSpawner component interaction. The way this works is by creating a fake interactor to simulate an XR controller.

<img width="407" height="147" alt="Screenshot 2026-04-07 223703" src="https://github.com/user-attachments/assets/e41c00a6-3b15-40af-a0d4-3f24cf760061" />

To emulate a button click by the controller, we pass in an argument with the interactable and interactor manually. This triggers any methods listening to selectEntered event, which the SpawnButton component is subscribed to.

<img width="395" height="261" alt="Screenshot 2026-04-07 223618" src="https://github.com/user-attachments/assets/723cbf59-e307-421f-9ec4-9c888914ad3f" />

## Specifications

### Formal Method Level

We use the .NET contracts for our formal specifications.

<img width="631" height="462" alt="image" src="https://github.com/user-attachments/assets/9d122871-61a1-4323-8962-77ca9498c585" />

We did not add any since ID4, but we have 3 classes across a component fully
covered.

### Informal Method Level

All methods merged into the repo continue to be accompanied by pre/post
conditions.

### Class level

# State of the system

Final Scene is Added

<img width="60%" height="60%" alt="image" src="https://github.com/user-attachments/assets/6211573f-0c12-45bc-8928-52f4437fd1e7" />

Now all portals are properly represented by their respective brain rooms.

## Hand-Off Work Left

[Stakeholder Handoff.pdf](https://github.com/user-attachments/files/26559888/Stakeholder.Handoff.pdf)


## Frontal Lobe Logic Minigame

<img width="520" height="229" alt="Picture1" src="https://github.com/user-attachments/assets/058be8df-5588-48b4-8fc6-9f00565c4791" />

The Frontal Lobe’s logic minigame is 98% complete and able to be extended however needed. There are currently 6 puzzles implemented, along with a short tutorial text. Due to time constraints, only the right hand’s controller functions with the game. Implementing a dual-hand setup should be easy, as some code artifacts for this functionality are present in the code.

## Parietal Lobe Minigame

A floating bubble containing a 3D model of the parietal lobe added. Tooltips are
applied for some small educational (UI) content delivery. On object hover, the
name of the lobe is displayed in front of the player.

https://github.com/user-attachments/assets/8ee7ba10-a331-4245-bf0f-b038aa28f91d

Two components:

- A BlockSpawner MVC component that spawns block prefabs on a designated area in
  the Parietal Lobe scene. It cycles through a list of fours block prefabs (in
  sequence), destroying the previously spawned block before instantiating the next
  one.
- A SpawnButton VC (no model) component that calls on BlockSpawner events to spawn/instantiate block prefabs on button press.

https://github.com/user-attachments/assets/93028f28-86a4-4119-8753-04a527deca25

Due to time constraints, here is what was completed yet not included in id5:

For a full view of the minigame implemented please click the link below.

https://usaskca1-my.sharepoint.com/personal/lol699_usask_ca/_layouts/15/stream.aspx?id=%2Fpersonal%2Flol699%5Fusask%5Fca%2FDocuments%2FCMPT371GroupProjectTeam2%2FParietal%20minigame%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Edfabc1bf%2D6c5f%2D4a42%2Dbf14%2D6e400b2f6315

Additional feature: Tooltips applied onto neuron wall design

https://github.com/user-attachments/assets/c2284649-d534-4f84-bfeb-fe3a4bee37b7

Reason for not being included: 8 components were implemented and a handful of asset changes were made in the process of completion. The team was not able to review all due to other academic responsibilities as the end of the semester approaches.

## Occipital Lobe Minigame
<img width="1169" height="663" alt="Screenshot 2026-04-07 141643" src="https://github.com/user-attachments/assets/6fa106bc-5701-4291-970f-b8c66090105d" />

The Occipital Lobe game is almost completely finished in implementation, but remains lacking in visual polish. We determined that it would be best to complete the logic, as visuals can be changed later easily with a bit of work in the Unity editor and 3d modelling or assets. 
From previous IDs, the user can start a level, move the blocks, place them in the guess box, and submit them. 

This ID, a level system, scoring, and a tutorial template was added. At the main start, there are now two objects to grab. One starts the tutorial, and the other the main game. A player in the tutorial must grab a similar block again to leave. Once the player beats a level, they see their scores and must grab an item to confirm moving to the next level. 

The implementation allows for easy additions of new levels and more items per level to make it easy to change with feedback that comes once the product is being used.



## Player Teleportation
Players are able to walk through portals and teleport to the designated scenes they're
connected to. The rig that the player controls stays persistent via DontDestroyOnLoad()
from PlayerService component. This keeps the rig persistent and singleton across scene
changes despite having one on each scene, keeping XR controls consistent.

## Project Builds

We have our final APK in the root folder of our Main branch. This includes the game and all features that we've worked on this semester.

# Communication with Stakeholder

**Date:** March 26th, 2026\
**Time:** 4:00pm-5:00pm\
**Location:** IN PERSON\
**Attendees:** Dr. Soo Kim, Dr. Stacey Lovo, entire team

### Major Items Discussed:

- Full walk through of game completion up to date
- Expectations of completion for remainder of project
- Indigenous content inclusion plans
- Adding multiple choice quizzes to parts of the brain with content that is related to that part of brain
- Educational content on part of brain to be displayed also on top wall of rooms
- Addition of neuron information
- Addition and logistics of background ambiance music
- Slight reshaping of brain model in main hub
- What is to be documented for the stakeholders and left to be completed at another time

### Decisions Made

- Presenting project to Whitecap reserve on April 14th, and would be nice to work with them to have help with what to include for indigenous content such as proper spelling and usage of language, and appropriate inclusion of indigenous symbols and content. ToolTips and shapes used in Occipital Lobe minigame will be easily changeable but changed on a later time by another member or group.
- Quiz prefab will be complete and in place but proper functionality and inclusion will be documented and left for stakeholder. Will be a placeholder MVP for presenting to Whitecap
- Educational content will be displayed on top wall in rooms. If not able to, the wall will be coloured the same colour as the brain to make the room look more full
- Lower priority, but a nice addition if able to. Will only be added in one room as an example for presenting to Whitecap
- Background music will be added, has to be free and open source to ensure no copyright issues. Music will be quiet background music for comfort
- Pending ability to change prefab, not a major issue but would be nice to add pending time. Move frontal lobe more down and temporal lobes more forward along with it
- Documentation to be left for them to be able to present to Whitecap and other reserves, and to download the game on to multiple other headsets prior to April 14th.
- Team photos with stakeholders and some laughs

Entire group was in attendance, and everybody got to show off their work and walk them through the entire experience.

# Bug Party

We ran our stakeholder meeting as a Bug Party as well where we first walked the stakeholders through playing the game, and then after having them ask us to perform tasks in the game. During this process, we found plenty of bugs such as some teleportation issues with heights between the rooms. Playing the game with an outside party and hvaing them ask us to perform tasks we had not thought about, or have been holding off and did not prioritize enough was extremely helpful.

<img width="435" height="301" alt="image" src="https://github.com/user-attachments/assets/c55affd3-0cb7-4331-bfa0-c647a6598b2f" />

# ID4 Retrospective

### What went well?

The team did a great job by having strong initiative and self governance and the understanding of the project as a whole. Individuals required a lot less help with swapping roles and responsibilities, and knowing what to do. This helped with task paralysis and motivation. It seemed the more members understood, the more the members were likely to contribute more. As well, our members continued to do a great job with communication, meeting, being transparent with personal planning and availability, and attending classes, tutorials, and meetings consistently. Also having a manual test team was extremely beneficial. The team managed to find a lot of bugs and issues that are needing to be figured out for ID5.

### What went less well?

Our project scope is quite large, and caused our members to overspend their time and efforts trying to meet requirements that are quite large for this semester. We had to do some backlog grooming for ID4 which is necessary and for par in these projects, but is a sign of over scoping. Though better, there was still an influx of contribution, some members are still not putting enough effort and time in to the project though making improvements from the previous ID. We also did not have enough members logging their AI usage, and not enough members reviewing the AI log. Lastly, mid/late semester burnout has caused motivation to slow which is something that will need to be corrected going in ID5.

### What do we want to try next?

We would like to try having more than 5 different members review an AI log submission. This is as per request and also believe more eyes on the AI document is beneficial and will mitigate potential AI usage risks and academic integrity. We would also like to try having a wider variety of members reviewing PR's. This will mitigate burnout and diversify eyes and people reviewing it. This would be beneficial to both the team, and to each member to gain more skills and confidence reviewing code and pull requests.

### What puzzles us?

Teleportation logic is something that brought our team through a journey of learning and tears. Figuring out the specifics and proper logic and physics of it was probably most puzzling as there were sometimes inconsistent issues such as the height of the teleporter being to high and falling endlessly. As well, making smaller, more manageable PR's is something that was giving us some grief but the clever idea of separating assets making the files changed and total changes to be much more manageable and likely that reviewers are actually fully reviewing the entire PR.

# Planning Poker

This deliverable, we had set up and planned to do planning poker but instead had used that time to have a stakeholder meeting and present our entire project to them. We had gone through our remaining tasks with them, and we discussed what they find are priorities for the remaining tasks and gave some insight on what to add or not worry about adding. We found this was an extremely beneficial use of time as direct planning with the stakeholder in person is important and effective, especially given the limited remaining time in the project.

# Inspections and Peer Reviews

[ID5_Inspections.pdf](https://github.com/user-attachments/files/26559090/ID5_Inspections.pdf)


# Risk Document

Our top 10 risk doc

[ID5 Risk Doc.pdf](https://github.com/user-attachments/files/26559477/ID5.Risk.Doc.pdf)

# CI/CD

The runner is versioned in the repo per GitHub standards​

It runs tests on each PR before merging​

All of our​

- Unit tests​
- Integration tests​
- System tests​
- Property tests​

Run through the same tooling​

(very extendable, property based testing added with just some
import lines, no changes needed to the runner on GitHub)​

Smoke tests are ALL the tests (not too expensive yet)​

Linting / style checks proposed – not implemented​

# Backlog Grooming

Our meeting with the stakeholders acted as a sort of backlog grooming meeting as our team had gone through our requirements to ensure we had met them, and we had refined issues that were to be done at a later time after consulting with Whitecap. Functional requirement FR-011 is one that will be consulted with Whitecap on using the correct words. Functional requirement Fr-009 was also prioritized and something that was easily included. It was decided with the stakeholder that we needed to use open source free audio and was to be background ambiance music.

# Guide for Professor Osgood + Lauresa to Our PRs

This section suggests how to review our PRs for the most user comfort.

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

# Requirements

## Functional Requirements

|        |                                                                                                                                                                                                                          |                                                                                                                         |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| FR-005 | As a portal, when the player interacts with me, I want transport the player to another scene                                                                                                                             | Completed                                                                                                               |
| FR-001 | As a 14–18-year-old user, I should be able to interact and explore a physical brain that is appropriate to my age so that I can gain positive benefit by visually interacting with components I am learning about        | Completed                                                                                                               |
| FR-002 | As a 14–18-year-old user, I should be able to learn something that either I don’t know already or isn’t too complex for my age so that I can benefit academically from the game                                          | Completed                                                                                                               |
| FR-003 | As a user, I should be able to physically interact with the VR Brain world beyond using non-VR controllers so that the game differentiates itself and leverages the advantage VR operations can give                     | Completed                                                                                                               |
| FR-009 | As a user, I want audio feedback when interacting with the objects inside the game so it's more immersive                                                                                                                | Completed                                                                                                               |
| FR-004 | As a user playing the game, I want to be able to have a main hub that I can see the brain in and navigate to any part I want so I don’t have to go through obstacles to navigate to parts of the brain I want to explore | Completed                                                                                                               |
| FR-008 | As a scene, I want the user to be able to retain immersion while playing the game by not allowing clipping through walls, minigames, objects, etc                                                                        | Completed                                                                                                               |
| FR-006 | As a user, I want colours and theming to enhance memory to recollect information about the brain                                                                                                                         | Completed                                                                                                               |
| FR-011 | As an Indigenous persons, I want to feel included and have my language displayed in the ToolTips so I can learn in my language                                                                                           | ToolTips are set up and can have proper Indigenous language included after stakeholder consults with Whitecap next week |
| FR-010 | As a user, I want fun facts about parts of the brain during scene transitions so that the wait time is not boring and I’m learning quick tidbits                                                                         | Not needed as there is no wait time                                                                                     |
| FR-007 | As a user, I want to have the brain incorporated into every room to instantly go to the ‘central hub’ such that other games are easily accessible                                                                        | To be completed at a future time                                                                                        |

## Non – Functional

|         |                                                                      |                       |
| ------- | -------------------------------------------------------------------- | --------------------- |
| NFR-001 | The game must run natively (no tethered setup to another computer)   | Completed             |
| NFR-010 | UI displays must be readable within 1m distance                      | Completed             |
| NFR-004 | Game load within 5 seconds – no noticeable loadings                  | Completed once in APK |
| NFR-008 | Minigame resets after player exits scene                             | Completed             |
| NFR-009 | Minigame should be continuous when steps away from it temporarily    | Completed             |
| NFR-002 | The maximum storage space for this game (TBD)                        | Undecided             |
| NFR-011 | System is constructed in a way that makes it cohesive and extendible | Completed             |
| NFR-003 | The game must deliver Educational Content                            | Completed             |
| NFR-005 | Less than 5 second animation in between scene transitions            | Not Needed            |
| NFR-006 | There must be accessibility for motion sickness                      | Completed             |
| NFR-007 | Minigame duration must not take longer than 5 mins                   | Completed             |
