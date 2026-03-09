Here is a list of every file in our hand-in so you can download all from one
place and not miss any. Note that each file will also appear later in the Wiki
in a more sensible location (appearing next to related material) and note too
that the order of appearance is the same for each.

- [ID3 Frontal Lobe Minigame Plan](https://github.com/user-attachments/files/25830664/Logic.Path.Game.Outline.Frontal.Lobe.pdf)
- [ID3 Occipital Lobe Minigame Plan](https://github.com/user-attachments/files/25830683/Occipital.Lobe.Game.Outline.pdf)
- [ID3 Parietal Lobe Minigame Plan](https://github.com/user-attachments/files/25828795/Parietal.Lobe.Room.and.Game.Outline.pdf)
- [ID3 Temporal Lobe Minigame Plan](https://github.com/user-attachments/files/25830696/Memory.Restore.Game.Outline.Temporal.Lobe.pdf)
- [StoryBoard.pdf](https://github.com/user-attachments/files/25831472/StoryBoard.pdf)
- [ID2_Retrospective.pdf](https://github.com/user-attachments/files/25827696/ID2_Retrospective.pdf)
- [ID2 Osgood Concerns.pdf](https://github.com/user-attachments/files/25832994/ID2.Osgood.Concerns.pdf)
- [Peer_Review_Inspection_Form ID3.pdf](https://github.com/user-attachments/files/25832907/Peer_Review_Inspection_Form.ID3.pdf)
- [VR_Brain_Game_Test_Matrix.xlsx](https://github.com/user-attachments/files/25831885/VR_Brain_Game_Test_Matrix.xlsx)
- [Test Results.pdf](https://github.com/user-attachments/files/25831997/Test.Results.pdf)
- [Test Strategy.pdf](https://github.com/user-attachments/files/25830836/Test.Strategy.pdf)
- [ID3_Tech_Stack.pdf](https://github.com/user-attachments/files/25827805/ID3_Tech_Stack.pdf)
- [ID3_Risk_Document.pdf](https://github.com/user-attachments/files/25833976/ID3_Risk_Document.pdf)
- [Requirements_Change_Log.pdf](https://github.com/user-attachments/files/25535319/Requirements_Change_Log.pdf)
- [Planning Poker.pdf](https://github.com/user-attachments/files/25831193/Planning.Poker.pdf)
- [ID3 Meeting Log.pdf](https://github.com/user-attachments/files/25832315/ID3.Meeting.Log.pdf)
- [Activity_Log_ID3.pdf](https://github.com/user-attachments/files/25833081/Activity_Log_ID3.pdf)
- [Activity_Log_Overall_Project.pdf](https://github.com/user-attachments/files/25833088/Activity_Log_Overall_Project.pdf)
- [ID3 AI Log.pdf](https://github.com/user-attachments/files/25832163/ID3.AI.Log.pdf)
- [ID3_Dev_Team_Handoff.pdf](https://github.com/user-attachments/files/25832215/ID3_Dev_Team_Handoff.pdf)
- [ID3 - Current State of Contribution.pdf](https://github.com/user-attachments/files/25832261/ID3.-.Current.State.of.Contribution.pdf)
- [ID3 Plan Table.pdf](https://github.com/user-attachments/files/25779756/ID3.Plan.Table.pdf)

# State of the system

Our VR Game is largely in the same state as the end of ID3. We split our dev
efforts wide this ID and have started 5 minigames in parallel. You will find all
these PRs for the work being accomplished in the wiki. Our previous ID consisted
of a fully completed main hub where the player would spawn and be able to
interact with a brain.

<img width="66%" height="auto" alt="PRs" src="https://github.com/user-attachments/assets/ab5756fe-dd57-4914-adca-2a9a814e1075" />

## Implemented and Merged to Main

### MVC Script Templating

Unity allows you to setup template scripts to create code files from. Charles
finished the script templates PR and so we can now ensure our usage of the
architecture is standardized plus dev time is shortened.

This image shows the editor view to create any of the templates.

<img width="66%" height="auto" alt="script-create" src="https://github.com/user-attachments/assets/40549e3c-ed4c-449a-9fc5-4374d71c58b8" />

This image shows the controller template's output .cs when the filename given
is `newController`.

<img width="66%" height="auto" alt="controller-templated" src="https://github.com/user-attachments/assets/a8bd6ef5-d494-4e02-bfce-e6cc539dad7e" />

### Brain Region Rooms

The brain rooms were designed and created by Reynan Jr., and they are now ready
to host each member's minigame going into ID4.

- Cerebrum
  ![Cerebrum](https://github.com/user-attachments/assets/57c9facb-26aa-440b-98ff-047be8ab5820)
- Frontal Lobe
  ![Frontal Lobe](https://github.com/user-attachments/assets/d3c13105-6db1-4ad1-b67c-07989b37f10d)
- Occipital Lobe
  ![Occipital Lobe](https://github.com/user-attachments/assets/01a512db-0fcf-443e-98f4-a00f55ba8c88)
- Parietal Lobe
  ![Parietal Lobe](https://github.com/user-attachments/assets/f5d19df2-48c3-4f18-947e-07b147edd434)
- Temporal Lobe
  ![Temporal Lobe](https://github.com/user-attachments/assets/7ccbbb87-5c82-46cc-a0dd-b1d90ed8e5f3)

## Being Polished for ID4

As mentioned earlier, the brain rooms are integrated BUT the minigames are in
development. Below is an overview of each minigame's progress.

### Brain Region Travel

Charles connected Reynan Jr.'s rooms using John's ID1 door logic, and the user
can now access each room. The XR Rig does not currently persist across rooms
which is a bug and we will tackle that in ID4.

### Frontal Lobe

This minigame being developed by Connor is going to implement a VR version of
the game Flow Free which correlates with the frontal lobe's responsibility of
cognitive function. A repo containing a Unity implementation of the game which
is not implemented in VR is being ported and expanded.

![LogicPath Game](https://github.com/user-attachments/assets/27908113-f99e-454b-9875-15a30de484fd)

The below file is the design document created at the start of the ID.

[ID3 Frontal Lobe Minigame Plan](https://github.com/user-attachments/files/25830664/Logic.Path.Game.Outline.Frontal.Lobe.pdf)

### Occipital Lobe

This minigame being developed by Derek is going to be a match the object game
to correlate with the occipital lobe's role of interpreting visuals. It is
inspired by the New Super Mario Bros game for DS minigame where you match a worm
from a varied set to the original presented at top.

![OccipitalLobeMVP](https://github.com/user-attachments/assets/95e764b9-a38b-4df1-a13e-e8223d304fd7)

The below file is the design document created at the start of the ID.

[ID3 Occipital Lobe Minigame Plan](https://github.com/user-attachments/files/25830683/Occipital.Lobe.Game.Outline.pdf)

### Parietal Lobe

This minigame being developed by Antoinette and Purity is going to be a 3D
assembly game where you build a reference shape using differently shaped blocks
and this correlates to the parietal lobe's role in providing spatial awareness.
The minigame is inspired by the VR game Blockworks where you build things out of
Legos.

![block_spawn](https://github.com/user-attachments/assets/aaadf72c-6d01-434f-a517-03049285b421)

The below file is the design document created at the start of the ID.

[ID3 Parietal Lobe Minigame Plan](https://github.com/user-attachments/files/25828795/Parietal.Lobe.Room.and.Game.Outline.pdf)

### Temporal Lobe

This minigame being developed by Joseph is going to play sounds and get the user
to identify which shape made the sound. This reflects the temporal lobe’s role in auditory processing and memory recognition.

![Temporal Lobe minigame](https://github.com/user-attachments/assets/f4c59a57-7d9e-4bce-ac80-17d9c7a3a570)

The below file is the design document created at the start of the ID.

[ID3 Temporal Lobe Minigame Plan](https://github.com/user-attachments/files/25830696/Memory.Restore.Game.Outline.Temporal.Lobe.pdf)

## Storyboard

<img width="%100" height="auto" alt="StoryBoard" src="https://github.com/user-attachments/assets/d2bc71eb-0ebc-434a-b8a4-837d22b378c4" />

[StoryBoard.pdf](https://github.com/user-attachments/files/25831472/StoryBoard.pdf)

# Accountable Roles and Responsibilities

For the accountable positions (Project Manager, Build Master, Risk Manager,
Dev Team Lead, Test Team Lead) you may find the respective shadow position
listed **_italicized_** beneath the accountable individual.

### Project Manager

- Logan Loopkey (lol699) <br>
  _Derek Wassill (ygi418)_

### Build Master

- Purity Ochang (axb736) <br>
  _Antoinette Rubia (mar092)_

### Risk Manager

- Logan Fossenier (hzv143) <br>
  _Logan Loopkey (lol699)_

## Development Team

- **Lead** Charles Gamboa (kgv201) <br>
  _Connor Hamelin (crh082)_
  - Connor Hamelin (crh082)
  - Derek Wassill (ygi418)
  - Joseph Obeng (yui253)
  - Purity Ochang (axb736)
  - Reynan Jr. Castro (rnc947)

## Test Team

- **Lead** John Thoms (gvr812) <br>
  _Leif Benson (xpr548)_
  - Anish Bhagat (cyn482)
  - Antoinette Rubia (mar092)
  - Leif Benson (xpr548)
  - Logan Fossenier (hzv143)

## Buddy Programming Pairs

Dev Test

- Charles (Lead) ⇄ John (Lead)
- Derek ⇄ Anish
- Purity ⇄ Antoinette
- joseph ⇄ Logan F
- Connor ⇄ Leif

Reynan Jr. is creating the styled rooms which will house the minigames, and as such he will be a hybrid that pairs with all groups focused on minigame implementation.

# ID2 Retrospective

Here is our retrospective of ID2 that we held in person at the start of ID3.

### What went well?

Our team made plenty of positive progress and ignited the excitement in the project, being able to see meaningful progress that is impressive. It feels the project is finally coming together and has set up a very strong structure to feed from going forward. We now finally have our hub scene implemented and present in the game, and we also have our door teleportation logic which are two foundational units of work. Our team did a fantastic job ensuring all tasks were accounted for and made an honest attempt to complete them. Our team did not do so well for ID0 or ID1, and I think our team bounced back and recovered phenomenally. Members picked up their efforts, more care was put into the work, and individuals who did so were highly rewarded with making the rest of their term in 371 easier. Some individuals have a strong grasp on the project and this is something that has been driving us to success, but we find some members slacking and we worry they will get left behind without increased effort on their part. Lastly, our communication has also been continuously strong.

### What went less well?

Some members in the team were not contributing equally, leading to concerns about workload imbalance. There were members who put in minimal time and effort, and some members who put in extravagant time. Some members who put in plenty of time did communicate that they had planned to work more on this ID acknowledging they have midterms the following ID and will be less available, whereas most of the members who did not contribute very much were not communicative of any sort of plan which is concerning. These lower contributing members are unfortunately continuing a theme throughout the semester, which is our number one concern. As well, though used plenty, the issue and kanban board could have been used better to keep track of tasks and have other members know what tasks need to be completed and which ones are being worked on. Development mistakes were made due to git workflow issues such as improper branching and commiting. There was cramming at the end of the deliverable that made planning hard for the Project Manager and a very late night for a handful of members. Some members left tasks to complete at the last minute, causing hand-in to be stressful, late, and hard to ensure all artifacts were included.

### What do we want to try next?

Our first task to start ID3 is to reorganize our folder structure to what we proposed in the presentation and have the folder organization set before branching off. Not doing this to start ID2 was something that put a delay on our project and mental patience. A small thing that goes a long way and is crucial for proper and clean software management. We are glad we learnt this at the expense of our time, and not our code quality. We are also going to try not renaming folders in branches. This caused unnecessary merge conflicts and inconsistencies that forced us to reach out to the member for clarity rather than standardizing. We believe starting off with this change will have a strong impact on our cleanliness. We are also planning on making more interim deadlines. Members have found having more deadlines for mid ID is easier for ensuring tasks aren't being left until the last minute, and planning is being done longer in advance rather than having deadlines come and be painfully behind. Also, we believe this will be a strong tactic for trying to get members to contribute more, and to hold those members accountable for those who are not. We are concluding that smaller tasks and more deadlines are less daunting and easier to contribute earlier to and plan for. We also have decided it is best to try reaching out to Dr. Osgood about our contribution issues with two members that have not been solvable thus far within the group.

### What puzzles us?

Member contribution imbalances and dealing with some members have been puzzling. There have been issues of potential inflating hours and claiming false work to meet a certain amount of hour of contribution in the ID and is extremely puzzling to deal with. Having to see a red flag, spend time trying to figure out what actually was worked on, and being able to have substantial evidence of such to bring them is puzzling. Select members refuse any accusations being put towards them but will continue to do the same puzzling thing. These members will claim hours of learning in ID’s and will have no work done and only have less than a month left in our semester. We have also had concerns of substantial AI usage fully completing tasks and dumping those code changes all in one commit with no AI usage logged. We then mentioned our concerns to the individual, and their overly long response of excuses to why that was, was also highly suspicious of being fully AI generated. These things are extremely puzzling to work with for obvious reasons as they can make an individual feel crazy and is extremely hard to deal with likely lying. It is puzzling knowing concerns are rightfully there that other members have brought up and discussing the concern with the individuals to then have them blow it up in your face denying.

[ID2_Retrospective.pdf](https://github.com/user-attachments/files/25827696/ID2_Retrospective.pdf)

# Communication with Stakeholder

**Date:** Continuous every Tuesday and other times if needed
**Time:** asynchronous\
**Location:** Remote Via Email\
**Attendees:** Dr. Soo Kim, Logan Loopkey

### Major Items Discussed:

- Status of overall project and changes made since last sprint

- Overall scope of project and decision on quantity of games per room

- Potential of annexing the brain stem implementation and setting it up to be done by a future group

- Timelines for ID3

- Shared outlines, timelines, plans, photos, videos, and current state of operational side of system

- Plans for ID4

- Plans for the rest of the project such as completing the rooms, decision/confirmation on games to choose, and setting up the project to be worked on by another future group

### Decisions Made

- Requirements change process will be used ID4 for all rooms to go from having multiple mini games each to only having 1 game each

- Requirement change for Brain Stem will be done in ID4 to adjust for over scoping

- Team will ensure requirements that are no longer being implemented are able to easily be added in the future and accounted and planned for.

# Feedback from Osgood

This document contains the concerns furnished by Professor Osgood with short explainers that state how/where/why/what (we) adress(es) the concerns, one by one.

[ID2 Osgood Concerns.pdf](https://github.com/user-attachments/files/25832994/ID2.Osgood.Concerns.pdf)

# Requirements

## Overall Project Requirements

No project requirements were changed this deliverable but requirements changes are needing to be made in ID4 when going through the requirements cahnge process with the stakeholder.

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

|         |                                                                      |
| ------- | -------------------------------------------------------------------- |
| NFR-001 | The game must run natively (no tethered setup to another computer)   |
| NFR-002 | The maximum storage space for this game (TBD)                        |
| MFR-003 | The game must deliver Educational Content                            |
| NFR-004 | Game load within 5 seconds – no noticeable loadings                  |
| NFR-005 | Less than 5 second animation in between scene transitions            |
| NFR-006 | There must be accessibility for motion sickness                      |
| NFR-007 | Minigame duration must not take longer than 5 mins                   |
| NFR-008 | Minigame resets after player exits scene                             |
| NFR-009 | Minigame should be continuous when steps away from it temporarily    |
| NFR-010 | UI displays must be readable within 1m distance                      |
| NFR-011 | System is constructed in a way that makes it cohesive and extendible |

# Inspection and Peer Reviews

Attached is the template, and inspection reports and peer reviews.

[Peer_Review_Inspection_Form ID3.pdf](https://github.com/user-attachments/files/25832907/Peer_Review_Inspection_Form.ID3.pdf)

# Tests

## Test Matrix

We reorganized the test matrix in accordance with feedback received in ID2. Files containing tests which relate to the functional or non-functional requirement are linked in its row.

- [VR_Brain_Game_Test_Matrix.xlsx](https://github.com/user-attachments/files/25831918/VR_Brain_Game_Test_Matrix.xlsx)

## Test Results

The results of our test suite which ran before final ID3 merge - Ran at 9:00pm, March 08

- [Test Results.pdf](https://github.com/user-attachments/files/25831997/Test.Results.pdf)

## Manual Testing Findings

Results found by Leif for game in its current state in main:
What works:

- Player spawns in the proper place

What doesn't work:

- The player can't go through the portals to go to different rooms - the room portals do not work, and degrade performance severely when approached
- There seems to be no player object
- ScaleOnHover is extremely inconsistent - scaling doesn't work on the brain model unless the parts are pointed at in specific directions

## Test Strategy

This is high-level document mapping the testing forest of our project with
examples of our individual test trees. Much can be gleaned about the system
architecture too from this overview.

## Unit testing

Development team responsibility - 3 unit tests per feature commit (feature commits should be about method size). It is good practice and preferable to develop test cases for methods before they are implemented - this system makes heavy use of interfaces, so you should already know at a high level how the methods you are implementing work.

Unit testing at the class and method level will strengthen confidence that individual pieces of the system work as is expected. This is because the tests should directly relate to the informal (and formal if applicable) specifications of the class and methods.
_Pre- & Post-conditions_

- Should directly relate to pre- and post- conditions - test valid pre-conditions, make sure tests that don't fulfill preconditions are properly caught/handled (likely from liberal assertion use within implementation)
- For tests that relate to valid preconditions, make sure the post conditions of the method are fulfilled

_Mock out any dependency classes (instance variables that are references to other classes) that are not the class that is being tested using NSubstitute. This will ensure that the results of the unit tests are not affected by any classes other than the one you are currently testing._

Examples - Assets/Tests, then any of the subfolders named `EditMode`

## Integration Testing

A significant portion of our integration testing will focus on interaction of MVC elements within some specific feature. For example a door, a room, or a specific mini-game.

These will be play-mode tests, meaning they use unity's actual runtime logic. This differs from edit-mode, which only tests individual classes and methods.

_Within each individual MVC component_

- You should have some tests for just the specific components. If any method uses a unity type (e.g. a collider) that would have been mocked out in unit testing, you should now test this method with an actual collider object. Cover all of the same cases as the unit tests (preconditions met and not met, validate post-conditions)

_Component Interaction_
Since in the way we have our MVC components set up -

- View has access to the controller
- Controller has access to Model
  You should have tests that correspond to both View-Controller interaction and Controller-Model interaction. Create explicit tests for each method both ways, again, testing valid/invalid pre-conditions, verifying post conditions.

This will build confidence that our system works properly at the level of individual features, since we are verifying that our informal requirements hold.

Examples: Assets/Tests, Folders labelled `PlayMode`

_Inter-Component Interaction_
If two components heavily interact with each other, for example the hammer and the colour blocks in our test spike game, You should write integration tests for those two objects. Call the methods that involve interaction between them, and again verify that our informal specifications are followed properly in the implementation.

Example - `Assets/Tests/Door/PlayMode/DoorController-SceneChanger.cs`
This tests the Controller portion of the door module with the SceneChanger

All of these automated tests at the unit and integration level will be included in our full test suite. This suite will be automatically run anytime an attempt is made to commit to our current development branch.

- Rerunning all tests ensures that nothing has been broken either by the addition of new features or the refactoring of old features.

## System Testing

Due to difficulties found when developing our test spike, automated system tests will for the most part not be used. It is not viable to create a large amount of automated tests that run through our game was what we found.

For full system tests, we will mostly be using automated tests, written with Gherkin syntax. This will allow these manual tests to follow a well defined structure, which will make our testing reproducible (consistent in recognizing when things work, or consistent in producing errors for specific test cases.)

In order to help with validating the results of these manual tests, heavy use of logging needs to be made within code.

Within methods that are executed when a specific action is fulfilled (e.g. specific case of collision handling (between two specific objects, with player, etc.), or a value added to data structure)

- Any time such a method successfully fulfills its purpose, you should include a `Debug.Log()` message.

```cs
"ClassName.MethodName() success"
```

_DO NOT DO THIS IN A METHOD THAT IS CALLED EVERY FRAME (i.e. within update)._

If there is an error case within implementation, before an assertion is triggered `Debug.LogError()` should be called. The development team should put a descriptive message here explaining what went wrong. Give the class name, the method name, and what argument or state situation caused this error to happen.

Since the logs are collected with gameCI, this will give us a record of these tests having taken place, and the success and failure of them.

These system tests should involve high level game interactions, things such as

- Mini-games working as expected (scoring, collisions, object interaction, visuals)
- XR interaction in general - a large portion of these test cases should be to validate that the player interacts with the world around them in an expected way
- Again verifying that different features work together, e.g. doors teleport players between scenes in a consistent, expected way.

These tests will build confidence that our system is working at the level of feature interactions. While the informal specifications of individual methods should be kept in mind (for teleportation logic tests for example, as this is an obvious, discrete action - can look directly at methods that handle this for test-case inspiration), a large portion of these tests will likely use higher level, almost acceptance test level criteria.

- Does this specific minigame work the way it should - when I perform this specific action does the expected outcome take place?

## Acceptance Tests

These will also follow the manual, gherkin structure. These tests will verify that our functional requirements are being met by our implementation. The things these test are a bit less concrete than our system tests, and the perceived success of any of the cases could be up for argument. As such, these tests should be carried out by multiple people - at least two from our test team

- Can I read this text at this distance?
- Does this minigame take at most five minutes to complete?
  Things like this.

[Test Strategy.pdf](https://github.com/user-attachments/files/25830879/Test.Strategy.pdf)

# Tech Stack

This is a UML created by Charles of our current integrated components.

<img width="754" height="647" alt="ArchitectureUMLDiagram" src="https://github.com/user-attachments/assets/2c3781e9-4ead-4648-9652-e7868c95bc5c" />

---

The below section outlines our tech stack. It does so through an illustrated example
describing the way our door code and our hub scene interact together, which
should give an overall picture of the whole codebase.

First off, is the Hub scene. This is located within our `scenes` folder with all
of our other scenes. Note the errors in the image.

<img width="66%" height="auto" alt="wiki1" src="https://github.com/user-attachments/assets/d91d17d1-0a54-4570-b729-b55e7668bda4" />

The above mentioned errors are due to the fact that on a fresh clone of the
repo, you will be unable to load scenes without first downloading the sample
code from XR Interaction Toolkit. This toolkit (and XR more broadly) bears the
brunt of the VR handling so that we do not need to write the code which makes
this possible, we only need to configure the provided assets. Note too that you
are forced to redownload the sample since we cannot sustainably version it
alongside our repo code (RE: ID0/ID1 commits).

<img width="66%" height="auto" alt="wiki2" src="https://github.com/user-attachments/assets/236a8005-9770-456d-9360-46d70c0988d2" />

Now that the samples are installed you can see that from the Hub Scene we can
run it and get a door prefab setup on each of the portals. The door prefab
demonstrates that we attach the model / view / controller scripts to the object
in the scene tree and then attach them together from the editor sidebar which is
why in the code we have `[SerializeField]` on fields in each layer to support
this drag and drop functionality.

<img width="100%" height="auto" alt="wiki3" src="https://github.com/user-attachments/assets/ee415a3e-970f-46d2-bff1-a1891752765d" />

When you go to build the project, you add all the relevant scenes to include. In
this case, I setup a demo build where only the hub scene will be built. Notice
how it has the scene ID set to 0.

<img width="66%" height="auto" alt="wiki4" src="https://github.com/user-attachments/assets/89e2e6d0-9c31-4a07-9f6f-e3d4c99fa462" />

Now another component that our project has (and the reason a component based
architecture was suggested for our architecture initially is because truly in
VR you break everything into components that are added to the scene tree. Now
we use MVC CBA.) is the SceneEnum, and for this we just need to keep the scene
IDs up to date with Unity's build assigned ID.

<img width="66%" height="auto" alt="wiki5" src="https://github.com/user-attachments/assets/33cb4c66-8f73-4212-8b82-76c26aa0ee37" />

Those are all the main links between the door code and the hub scene, and shows
off how we use MVC and the Unity Editor to connect all our scripts together
and how we communicate between different parts of the application. The last bit
which is the user interactability happens at runtime, where an `XR Rig` in the
scene tree serves as the player interface to the game. We use normal game dev
techniques such as detecting collisions between the `XR Rig` and the door to
initiate portal (door) transfer.

Note too that we now have a standardized base `Model.cs`, `View.cs`, and
`Controller.cs` that lives in `VRGame/Assets/ScriptTemplates` and we inherit
from it across the project. This allows for standardized pre-condition checks
on the model/view/controller references.

### Test Hooks

Our test hooks are internal methods (including getters and setters) in our `.cs`
files that we expose via `internals.cs` files which cause the assembly to become
a friend assembly with the test assembly so that ONLY our test code can access
those hook methods.

We DO NOT have test hooks at the in-game UI level yet. We very easily can, by
exposing these methods (and we can trigger logging for Gherkins and such when
doing this UI type interaction) because we DO NOT NEED these test hooks in game
yet. They will come into play when we are testing the minigames.

### Multi-level logging

We use Unity.Debug to get our logging multi-level. We have `normal`, `warning`,
and `error` levels. These go straight to the console, and GameCI aggregates them
on the cloud. Search for `Debug.Log(` or `Debug.LogWarning(` or
`Debug.LogError(`.

### Mocking

We use NSubstitute, and you can see it in every single one of our Unit Tests.
It works by taking an interface and then functioning off of that, and due to our
commitment to using interfaces ubiquitously NSubstitute integrates seamlessly.
Search for `Substitute.`.

### Pre-conditions / Post-conditions

We have been unerringly rigorous in our usage of pre/post conditions. You'll
find each method (including getters and setters) annotated properly bar 2-5
methods from ID0 that are yet to be updated but that represent a negligible
fraction of our method corpus. Search for `/// <pre-condition>` or
`/// Precondition` (yes we intend to standardize on the latter).

### Assertions

We use assertions every single time we have pre-conditions on a method. Our
coverage is near perfect, I found one case of a pre-condition not backed by an
assertion. Search for `Assert.`.

This PDF is from ID1 detailing the technologies we have used, and remains **unchanged**.

[ID3_Tech_Stack.pdf](https://github.com/user-attachments/files/25827845/ID3_Tech_Stack.pdf)

# Risk Document

The state of current risks is very similar to the last deliverable. However,
there have been some small moves in the rankings and slight changes to
descriptions.

[ID3_Risk_Document.pdf](https://github.com/user-attachments/files/25833984/ID3_Risk_Document.pdf)

### Risks That Were Realized

- our #1 risk continues to plague us. We have implemented every single
  mitigation plan, and we have moved through every single contingency plan and
  only have the final option left.

- our #3 risk also is also aggressively attacking us. It appears in subtle ways
  where you can't quite put your finger on it for sure, but certainly it is
  present and is causing more review time to be burned through. We're reviewing
  and flagging problem areas in our Discord communication, but sometimes other
  people have had to step in to redo code, or code had to be discarded. In some
  cases improvement is being seen.

### Risks That We're Mitigating

- our #2 risk has not come about, but our knowledge sharing + shadowing +
  working at the start of the ID is keeping us protected so far. Our long term
  scans suggest that the next ID will have the next round of midterms, and then
  after that people will start focusing on Finals.

- our #4 risk sort of snuck up on us this ID. It resembles risk #6 but is more
  insiduous as the #6 risk discusses the rate of skill increase, and this risk is
  considering a skill ceiling. It is not causing delays in the current PRs, but we
  can forsee it being a big issue next ID when some branches are attempted to be
  merged and reviews are requested. Mitigation means we try and keep everybody
  engaged and listening at team meetings to our style and processes.

- our #5 risk is being mitigated by focusing on good tests with each PR.

- our #6 risk is being mitigated by the tutorial we ran.

- our #7 risk is being mitigated through staying interface based, but one of
  Charles' branches may be being bit by this risk and we'll see in ID4.

- our #8 risk seems to be mitigated by the new folder structure, we will see
  after all the merges in ID4.

- our #9 risk was mitigated somewhat by an investigation performed by Logan F
  at the start of the ID, and we will see if the new system is sustainable.

- our #10 risk is being mitigated by our limit on assets being used. We are
  monitoring it.

# CI/CD

We have our repo configured to block PR merge requests into our GitFlow branches
and into `main` when they don't have 2 approvals by someone other than the last
commiter, OR when they fail tests.

Smoke testing!!

# Requirements Change Control Process

The team made one non functional requirement in ID3 for cohesion and better software practices. There will be more need to use the change request proecss for ID4 between the team and the stakeholder. The team, project manager, and stakeholder have all come to an agreeance that one game per room is sufficient and preferred, and as well the Brain Stem will not be completed this project but will rather be set up to be continued by a future team. The below is the same approval workflow we had set in ID3.

### Change Request

|                      |                                                                            |
| -------------------- | -------------------------------------------------------------------------- |
| Change ID            | CR-001                                                                     |
| Requestor            | John Thoms                                                                 |
| Date                 | March 8th, 2026                                                            |
| Description          | NFR-011                                                                    |
| Impact               | Necessary                                                                  |
| Justification        | Its good to have that set in stone that we set the system up in such a way |
| Proposed Sprint      | ID3                                                                        |
| Team Approval        | Logan Loopkey, Logan Fossenier, John Thoms                                 |
| Stakeholder Sign-Off | NFR- no need for stakeholder approval                                      |

[Requirements_Change_Log.pdf](https://github.com/user-attachments/files/25535319/Requirements_Change_Log.pdf)

# Planning Poker

For planning poker our team, we decided that everybody is going to do 20 hours. Everybody was responsible for picking the work they wanted to do. We assumed everybody gauged their game to be ~20 hours. We estimated the games would be worth 13-20 points. We are about 50% completion of our games and so our velocity is not what we thought it was meaning our games took longer than we had anticipated. We are doing a full-in-person planning poker meeting on Thursday, March 12th with physical cards and go through the remaining tasks for the entire term. We are going to prioritize this as we have not in the previous deliverables and find that it affected us with project scope this deliverable.

- [Planning Poker.pdf](https://github.com/user-attachments/files/25831193/Planning.Poker.pdf)

# Group Logs

### Meeting Log

[ID3 Meeting Log.pdf](https://github.com/user-attachments/files/25832315/ID3.Meeting.Log.pdf)

### Activity Log

### ID3 Log

[Activity_Log_ID3.pdf](https://github.com/user-attachments/files/25833081/Activity_Log_ID3.pdf)

### Total Project Contribution

[Activity_Log_Overall_Project.pdf](https://github.com/user-attachments/files/25833088/Activity_Log_Overall_Project.pdf)

### AI Use Log

[ID3 AI Log.pdf](https://github.com/user-attachments/files/25832163/ID3.AI.Log.pdf)

# Team Knowledge Sharing

[ID3_Dev_Team_Handoff.pdf](https://github.com/user-attachments/files/25832215/ID3_Dev_Team_Handoff.pdf)

# Team Contribution

[ID3 - Current State of Contribution.pdf](https://github.com/user-attachments/files/25832261/ID3.-.Current.State.of.Contribution.pdf)

# ID3 Team Plan

A lack of concrete deadlines throughout the deliverable was perceived in our
last ID2. To tackle this drag on productivity that we felt fed into
procrastination we have set out a schedule of dedalines.

---

### Deadlines

**February 28 @ 11:59 PM** – Mini‑game outlines due for all lobes

**March 1 @ 11:59 PM** – All PRs closed and all merge conflicts resolved (all carry‑over work from previous ID)  
**March 1 @ 11:59 PM** – First room (Occipital Lobe) completed for others to reference

**March 3 @ 11:59 PM** – 50% of game implementations completed by all members

**March 5 @ 11:59 PM** – Game incorporated into respective lobe room  
**March 5 @ 11:59 PM** – Game completed or ≥80%; stakeholder updated and change request filed & approved  
**March 5 @ 11:59 PM** – **FEATURE FREEZE**

**March 7 @ 11:59 PM** – All testing integrated; remaining work documented and shared with team

**March 8 @ 12:00 PM** – All remaining non‑feature work identified and actively being completed  
**March 8 @ 4:00 PM** – **CODE ADDITION FREEZE**  
**March 8 @ 7:00 PM** – All PR changes and merge conflicts resolved; all ID3 code complete in `main`  
**March 8 @ 8:00 PM** – All ID3 artifacts completed  
**March 8 @ 9:00 PM** – All logs frozen and submitted via wiki  
**March 8 @ 10:00 PM** – **ID3 COMPLETE**

**March 9 @ 11:59 PM** – ID3 presentation slides due

**March 10 @ 2:00 PM** – ID3 Presentation

---

### **371 Personal Health Freeze (based on ID3 contribution & status)**

We have a series of contribution freezes which are to reduce the risk of burn
out.

**March 9** – Freeze for all non‑presenters (presenters = lowest contributors of
ID2 or those interested in presenting)  
**March 10** – Freeze for all non‑presenters (presenters = lowest contributors of ID2 or those interested in presenting)  
**March 11** – Freeze for all presenters; non‑presenters resume work

---

ID3 plans for team 2: These plans are found elsewhere and has duplicates, this was the file that was shared with the group at the beginning of the deliverable.
[ID3 Plan Table.pdf](https://github.com/user-attachments/files/25779756/ID3.Plan.Table.pdf)

Below are plans and outlines that were made for implementation this deliverable. Each pair of members are responsible for a room and a game, and final completion of rooms and 2-3 games will extend to ID4. Members will have a "base" room that is in heavy need of decoration and designing but will be functionable enough to incorperate their game in to the room.

# ID4 Plans

<img width="942" height="676" alt="Screenshot 2026-03-08 200400" src="https://github.com/user-attachments/assets/b0d3785d-4a65-44ba-9731-2c50223d9d16" />

<img width="942" height="676" alt="Screenshot 2026-03-08 200413" src="https://github.com/user-attachments/assets/f14ea1f1-5090-420e-9100-0cd037c97fc6" />

<img width="942" height="676" alt="Screenshot 2026-03-08 200426" src="https://github.com/user-attachments/assets/3716e3ea-dcc7-4c6f-9050-7855a78fc5c3" />

<img width="942" height="676" alt="Screenshot 2026-03-08 200437" src="https://github.com/user-attachments/assets/c48a007a-6dae-46aa-9056-892450c32fb0" />

<img width="942" height="676" alt="Screenshot 2026-03-08 200450" src="https://github.com/user-attachments/assets/5ad7c5ec-817e-4c9a-9f44-a171a9989d03" />

<img width="942" height="676" alt="Screenshot 2026-03-08 200503" src="https://github.com/user-attachments/assets/d2be8b24-9ae3-4642-b49d-7fc09c29a758" />

<img width="942" height="676" alt="Screenshot 2026-03-08 200513" src="https://github.com/user-attachments/assets/ad02ab99-84f2-4f4c-899a-3cfeddd55f04" />

<img width="942" height="676" alt="Screenshot 2026-03-08 200522" src="https://github.com/user-attachments/assets/55edb941-a921-4395-9e96-e54aaf476458" />

## ID4 Mini Milestones

|        |                                                                                                                                                                                                            |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MM-001 | Planning poker with group at first meeting of ID4 to go through requirements and issues to negotiate complexity and restructure any issues needed                                                          |
| MM-002 | Complete 3 peer reviews in the first week of ID4 to ensure members are on the right track and having their work reviewed                                                                                   |
| MM-003 | Resolve other PR’s that did not make the feature freeze and are ready waiting to go for Wednesday's deadline for ID2 to pass                                                                               |
| MM-004 | Walk through role responsibilities with shadows to ensure all shadows are prepared in the case of an emergency or any role changes                                                                         |
| MM-005 | Delete all branches from previous ID to ensure a clean slate and that all members are starting from the right point                                                                                        |
| MM-006 | Clean up Issue board and start fresh for ID4. Move any necessary issues that did not make it on ID2 to ID3 milestone and close any duplicates                                                              |
| MM-007 | Walk through ID3 hand-in as a group to see missed artifacts and hold members accountable for those who have not been participating. Then use this to plan ID4 and what the team needs to do moving forward |
| MM-008 | Have a team knowledge sharing meeting showing off progress with each members games and rooms                                                                                                               |
