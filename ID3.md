Here is a list of every file in our hand-in so you can download all from one
place and not miss any. Note that each file will also appear later in the Wiki
in a more sensible location (appearing next to related material) and note too
that the order of appearance is the same for each.

- [link 1](www.google.com)
- [ID2_Retrospective.pdf](https://github.com/user-attachments/files/25827696/ID2_Retrospective.pdf)
- [ID3_Tech_Stack.pdf](https://github.com/user-attachments/files/25827805/ID3_Tech_Stack.pdf)

# State of the system

Our VR Game is largely in the same state as the end of ID3. We split our dev
efforts wide this ID and have started 5 minigames in parallel. You will find all
these PRs for the work being accomplished in the wiki. Our previous ID consisted
of a fully completed main hub where the player would spawn and be able to
interact with a brain.

$${\color{red}TODO}$$
INSERT SCREENSHOT HERE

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

$${\color{red}TODO}$$
INSERT PHOTOS + VIDEOS HERE

### Brain Region Travel

Charles connected Reynan Jr.'s rooms using John's ID1 door logic, and the user
can now access each room. The XR Rig does not currently persist across rooms
which is a bug and we will tackle that in ID4.

$${\color{red}TODO}$$
INSERT PHOTOS + VIDEOS HERE

## Being Polished for ID4

As mentioned earlier, the brain rooms are integrated BUT the minigames are in
development. Below is an overview of each minigame's progress.

### Frontal Lobe

This minigame being developed by Connor is going to implement a VR version of
the game Flow Free which correlates with the frontal lobe's responsibility of
cognitive function. A repo containing a Unity implementation of the game which
is not implemented in VR is being ported and expanded.

$${\color{red}TODO}$$
INSERT PHOTOS + VIDEOS HERE

The below file is the design document created at the start of the ID.

$${\color{red}TODO}$$
INSERT DOC HERE

### Occipital Lobe

This minigame being developed by Derek is going to be a match the object game
to correlate with the occipital lobe's role of interpreting visuals. It is
inspired by the New Super Mario Bros game for DS minigame where you match a worm
from a varied set to the original presented at top.

$${\color{red}TODO}$$
INSERT PHOTOS + VIDEOS HERE

The below file is the design document created at the start of the ID.

$${\color{red}TODO}$$
INSERT DOC HERE

### Parietal Lobe

This minigame being developed by Antoinette and Purity is going to be a 3D
assembly game where you build a reference shape using differently shaped blocks
and this correlates to the parietal lobe's role in providing spatial awareness.
The minigame is inspired by the VR game Blockworks where you build things out of
Legos.

$${\color{red}TODO}$$
INSERT PHOTOS + VIDEOS HERE

https://github.com/user-attachments/assets/b1692ca7-50e0-4f21-8a8f-7c34bed3f098


https://github.com/user-attachments/assets/6a8b08e1-f257-4b91-b7df-4482905c615f


The below file is the design document created at the start of the ID.

[Parietal Lobe Room and Game Outline.pdf](https://github.com/user-attachments/files/25828795/Parietal.Lobe.Room.and.Game.Outline.pdf)


### Temporal Lobe

This minigame being developed by Joseph is going to play sounds and get the user
to identify which shape made the sound. This reflects the temporal lobe’s role in auditory processing and memory recognition.

$${\color{red}TODO}$$
INSERT PHOTOS + VIDEOS HERE

The below file is the design document created at the start of the ID.

$${\color{red}TODO}$$
INSERT DOC HERE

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

**Major Items Discussed:**

$${\color{red}TODO}$$


# Feedback from Osgood


This document contains the concerns furnished by Professor Osgood with short explainers that state how/where/why/what (we) adress(es) the concerns, one by one.

$${\color{red}TODO}$$
INSERT OSGOODS CONCERNS


# Requirements

## Overall Project Requirements

$${\color{red}TODO}$$
NEED TO BE MODIFIED IF ANY REQUIREMENTS HAVE CHANGED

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
| MFR-003 | The game must deliver Educational Content                          |
| NFR-004 | Game load within 5 seconds – no noticeable loadings                |
| NFR-005 | Less than 5 second animation in between scene transitions          |
| NFR-006 | There must be accessibility for motion sickness                    |
| NFR-007 | Minigame duration must not take longer than 5 mins                 |
| NFR-008 | Minigame resets after player exits scene                           |
| NFR-009 | Minigame should be continuous when steps away from it temporarily  |
| NFR-010 | UI displays must be readable within 1m distance                    |

# Inspection and Peer Reviews

Attached is the template, and inspection reports and peer reviews.
$${\color{red}TODO}$$
INSERT INSPECTIONS AND PEER REVIEWS


# Test Strategy

This is high-level document mapping the testing forest of our project with
examples of our individual test trees. Much can be gleaned about the system
architecture too from this overview.

$${\color{red}TODO}$$
INSERT TEXT VERSION OF TEST STRATEGY

$${\color{red}TODO}$$
INSERT PDF HERE

# Tech Stack

$${\color{red}TODO}$$
IT SHOULD BE CONSIDERED TO MAKE A UML OF THE SYSTEM (AT LEAST AT THE COMPONENT
LEVEL)

This section outlines our tech stack. It does so through an illustrated example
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

# Requirements Change Control Process

There has not been any changes to our requirements change process, but there will be the need to use it for ID4 between the team and the stakeholder. The team, project manager, and stakeholder have all come to an agreeance that one game per room is sufficient and preferred, and as well the Brain Stem will not be completed this project but will rather be set up to be continued by a future team. The below is the same approval workflow we had set in ID3. 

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


# Group Logs

### Meeting Log



### Activity Log



### AI Use Log



# Team Knowledge Sharing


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

ID3 plans for team 2 ->
[ID3 Plan Table.pdf](https://github.com/user-attachments/files/25779756/ID3.Plan.Table.pdf)

Below are plans and outlines that were made for implementation this deliverable. Each pair of members are responsible for a room and a game, and final completion of rooms and 2-3 games will extend to ID4. Members will have a "base" room that is in heavy need of decoration and designing but will be functionable enough to incorperate their game in to the room.

## Cerebrum

### Cerebrum Room

**Overview**

Your cerebrum is the largest part of your brain and handles conscious thoughts and actions.
Different areas within your cerebrum also have different responsibilities, like language,
behaviour, sensory processing and more. Areas of your brain also commonly work together on
the same tasks, helping you understand what’s happening in the world around you. Because of this, our Cerebrum will act as a room that hosts the four lobes, as it does in real life.

<img width="376" height="284" alt="Image" src="https://github.com/user-attachments/assets/cac212a7-ffdd-4a62-9051-411bf9783fd3" />

- Layout will look like a science experimental lab with portals leading to other parts of the
  cerebrum. As well as the brain on the side for easy navigation.
- Orange color theme (optional)
- Minigame in the middle of the room

## Frontal Lobe

### Frontal Lobe Room

to be done

### Frontal Lobe Logic Path Game

### Overview

For one of our minigames, we decided to go with the idea of a logic path game.
Inspired by the mobile game Flow Free, we decided we wanted to implement
something like that in our VR experience. Best designed for our Frontal Lobe
area of our game, the logic path game will challenge the user’s thinking and
problem-solving ability.

### Inspiration

<img width="204" height="191" alt="Image" src="https://github.com/user-attachments/assets/9c867798-ecb2-4099-b63d-2f2f19ef4501" />

```
Figure 1 : Flow Free by Big Duck Games https://www.bigduckgames.com/flowfree
```

### Gameplay Mechanics

### Pipe Connection Mechanics

- Grid based puzzle board
  o 3D grid inside of the Frontal Lobe area
- Coloured endpoint connections
  o Matching coloured dots for the user to connect to
- Pipe drawings
  o As the user moves from endpoints, a pipeline should be drawn
- Grid cells
  o Each grid should have a clear distinction between other cells, as
  well as no overlapping should occur
- How to win
  o After all matching endpoints are connected, the puzzle is complete

### Game Rules

- Colour matching
  o Each coloured endpoint should be connected to the matching
  colour
- No overlaps
  o Pipes cannot cross over each other
- No blank spaces
  o For the puzzle to be complete, all spaces of the grid must be
  occupied by a section of a pipe
- No branching
  o All pipes are single line paths, there will be no branching

### Difficulty

- 4x4 grids with 3 or 4 coloured pairs
- 5x5 grids with 4 or 5 coloured pairs
- 6x6 grids with 5 or 6 coloured pairs

### User Experience

#### In-Game UI

- Puzzle Display
  o Clear visualization of the endpoints, grids, paths
- Reset Button
  o The user can press a reset button to restart the puzzle if they get
  stuck
- Hint System
  o The user can press a hint button to show one of the possible paths
- Progress Indicator
  o The count of the puzzle will be displayed so the user can see how
  far they need to go to finish the game

#### Feedback

- Real-Time Pipe Visualization
  o As the user is dragging the endpoints, pipes will render smoothly
  with the associated colour
- Validation Feedback
  o Background colour flashes green when a coloured pair is
  connected, flashes red if wrong colour is connected
- Audio Cues
  o Click/snapping sounds as pipe is drawn through the grids, a chime
  plays when the puzzle is complete
- Level Completion Screen
  o After completing a level, the grid shows that the level is complete,
  with the time it took, and the number of moves taken

#### Controller Interactions

- Trigger Buttons
  o Holding the trigger button allows the pipes to be drawn
- Moving Controller
  o Physically moving the controller determines what direction the
  pipes will be drawn
- Releasing Trigger
  o Releasing the trigger button confirms the placement of the pipe

### Content Scope

#### Puzzle Count

- 3 - 5 total puzzles
- May focus on only 4x4 and 5x5 grids for the time we have
- Per-puzzle time should be around 2-5 minutes
- Total minigame duration should be 10 - 15 minutes
- Focus on quality more than quantity

#### Visual Design

- Vibrant Colours
- Grid Visualization
  o Clear indication on which grids are being interacted with
- Smooth pipe rendering
- Simple 3D models

#### Audio

- Background ambiance
- Interactive sounds

### Gherkin Tests

Feature: Drawing lines
Rule: Player must be able to draw lines properly

Scenario: Beginning of successful line draw

- Given coloured line is not drawn yet
- When player is aiming at coloured line starting position
- And player presses and holds trigger
- And player drags aim across adjacent tiles that are not blocked or occupied
- Then coloured line begins drawing
- And starting panel and adjacent panel update accordingly

Scenario: Continuing line draw

- Given player is currently drawing a coloured line that is valid
- When player’s aim shifts to an adjacent panel that is unoccupied
- Then line extends to adjacent panel
- And previous panel and adjacent panel update accordingly

Scenario: End of successful line draw

- Given player is currently drawing a coloured line that is valid
- When player releases trigger
- And player is aiming at an endpoint
- Then coloured line is drawn

Scenario: Unsuccessful line draw

- Given player is currently drawing a coloured line that is otherwise valid
- When player’s aim shifts to an adjacent panel that is a block or another coloured line’s segment or itself (if it isn’t the segment immediately before the player’s aim)
- Then coloured line is cleared and the associated panels reset
- And sound plays

Scenario: Reversing line draw

- Given player is currently drawing a coloured line that is valid
- When player’s aim shifts to the segment immediately before the current one
- Then current panel is reset

Scenario: Resetting line

- Given there is a coloured line drawn
- When player is aiming at a coloured line
- And player presses and releases trigger
- Then coloured line and the associated panels reset

Rule: Game must have proper completion handling

Scenario: Initialization

- Given player begins game
- Then no lines are drawn
- And game is not complete

Scenario: Completing line

- Given player completes line
- And not all lines are complete
- Then game is not complete

Scenario: Completing game

- Given player completes line
- And all lines are now complete
- Then game is completed

## Occipital Lobe

### Overview

Your occipital lobe, the smallest and rear-most of the lobes, is the visual processing hub of your brain. This area processes visual signals and works cooperatively with many other brain areas. It plays a crucial role in language and reading, storing memories, recognizing familiar places and faces, and much more. (Cleveland Clinic)

Our game is designed to test the visual recognition skills of the player, using the main functions of the occipital lobe.

<img width="411" height="286" alt="Screenshot 2026-03-08 105926" src="https://github.com/user-attachments/assets/d3842193-ff55-4bf1-b18d-1bbd0d7f1959" />

### Room

- The main requirement is a door/portal to the main hub, a brain model (like the one in the main hub) with the occipital lobe highlighted, and a minigame area.
- Red color theme (depending on others)
- Eye/glasses/visual recognition theming (eye test chart, glasses, patterns, rainbow for colours)

### Game

### Match the Object (better name needed)

For this minigame, we wanted to go with something related to the occipital lobe’s role of
interpreting visuals (including colour, shape, distance, depth, patterns, etc.) and remembering/recognizing it. The idea is inspired by this game from New Super Mario Bros for
the DS:

<img width="131" height="196" alt="Screenshot 2026-03-08 110611" src="https://github.com/user-attachments/assets/e4fd0377-bf47-47b3-a4f3-b220ca91e03f" />

The basic idea is that the user must select the Wiggler on the bottom
that matches the one on the top. To incorporate VR, we will have a goal
item in a clear box, and several similar objects on a table to pick from.

### Gameplay Mechanics

#### General/How to play

- The game starts with one “goal” object in a clear box, and several
  (3-5 likely) similar objects on the table, with only one that is identical to
  the original.
- The user can interact with the options on the table, including grabbing and rotating the
  items
- Once the user has made their choice, they place the object they believe matches in a
  basket
   If they are correct, the game will notify them and proceed to the next level after
  user confirmation
   If they are incorrect, the game will notify them and they continue with the
  remaining objects on this level
- The user will start with a base score per level. It decreases with incorrect guesses and
  time elapsed

#### Difficulty

There are several ways to modify the difficulty:

- Number of items to choose from
- Different shapes among the objects
- Different patterns among the objects
- Different sizes among the objects
- Objects move when they aren’t grabbed

### User Experience

#### In-Game UI

#### • X``

#### Feedback

- Objects light up when controller is in position to grab it

- Audio + colour cues for correct/incorrect guesses
- Audio/visual cues for low time remaining

#### Controller Interactions

- Trigger Buttons
   Hold trigger when hand/controller is over a block to grab it
   Release trigger to let go of block (Should return to original place on table)
- Regular Locomotion
   User can walk around to see objects from different angles
- Collisions or Grab
   The user must either push or grab a confirmation button after putting their guess
  in the bucket

### Content Scope

#### Puzzle Count

- At least 5 puzzles
- Typically give 30-60 seconds, depending on the difficulty
- Want total time to be around 7-10 minutes, including downtime between levels

#### Visual Design

- Lots of use of patterns and colours to highlight occipital lobe’s function
- Use colours for communication: green = correct, red = wrong, yellow = low time, etc
- Simple 3d models with colour/pattern differences etc for the objects

#### Audio

- Background ambiance
- Interactive sounds (grab, correct guess, incorrect guess)

## Parietal Lobe

### Overview

The parietal lobe, located in the upper-rear brain, is primary for processing sensory information
(touch, temperature, pain), spatial awareness, and navigation. It integrates input to help us
understand 3D space, manipulate objects, guide movement, and manage language/math skills.
(Cleveland Clinic)

Our game focuses on those areas highlighted testing users' spatial awareness and their
understanding of the 3D space by manipulating objects to match a 2D image in 3D space.

### Room

We would initially have a basic room initially with portals (doors) that go to the main hub scene
and the previous room and in that basic (empty room) all would exist is doors with our game in
the middle. Layout of the parietal Lobe Room inserted here.

### Game

#### Match The Pose Game MVP Outline (working title)

For our minigame, we went with the idea of assembling parts in the 3d space to match a 2d
image. Inspired by the VR game Blockworks. But instead of Legos, it is other types of blocks
and shapes. In game there will be a selection area, where users select the blocks they want, and a
placement area where users are supposed to make the pose. There would be a dashboard similar
to Blockworks what would contain the buttons associated with the game such as reset button etc.

### Inspiration

<img width="338" height="192" alt="Screenshot 2026-03-08 111213" src="https://github.com/user-attachments/assets/e7591b8a-1569-4d49-b73d-7fff074d2ec8" />

```
https://youtu.be/JlwdKSvTlD0?si=9zsK2v_XOwuIFXWq&t=
```

### Gameplay Mechanics

#### Block Placement Mechanics

- Selection area
  - All 3D blocks that exist in the game are laid out for the user to pick
- Placement area
  - Where the pose is made
- Goal Image
  - If the user has a block selected in hand a 3d highlighted version should be always
    shown
- Blocks
  - Each block should have a clear shape and colour distinction between other blocks
    so no overlapping should occur.
- How to win
  - Match the pose created to the 2d image using all the blocks provided.

#### Game Rules

- No overlaps
  - Only one block can be placed in one spot.
- Puzzle Area
  - All blocks must be placed from the selection area to the puzzle area to be counted
    as used.

#### Difficulty

- 5 - piece Puzzles. The user is given more pieces than needed
- 10 - piece Puzzles. The user is given more pieces than needed
- 15 - piece Puzzles. The user is given more pieces than needed
- 20 - piece Puzzles. The user is given more pieces than needed

### User Experience

#### In-Game UI

- Outline Display
  - Clear visualization of the blocks and placements.
- Reset Button
  - The user can press a reset button to restart the puzzle if they get stuck
- Hint System
  - The user can press a hint button to show which 2 or 3 blocks are touching
- Progress Indicator
  - The count of the blocks placed and still needed will be displayed so the user can
    see how far they need to go to finish the game.

#### Feedback

- Real-Time Placement Visualization
  - As the user is looking for where to place the block, the highlighted version of the
    block will render smoothly with the associated colour
- Validation Feedback
  - Background colour flashes green when a coloured pair is connected, flashes red if
    wrong colour is connected
- Audio Cues
  - Click/snapping sounds as a block is dropped in place or attached, a chime plays
    when the puzzle is complete.
- Level Completion Screen
  - After completing a level, the pose image shows that the level is complete, with the
    time it took.

#### Controller Interactions

- Trigger Buttons
  - Holding the trigger button close to a block, picks said block up
- Moving Controller
  - Points to where the block would be placed by highlighting the shape of the block
- Releasing Trigger
  - Releasing the trigger button places said block in the desired spot.

### Content Scope

#### Puzzle Count

- 3 - 5 total puzzles
- May focus on only 5 – 10 different pieces for each puzzle
- Per-puzzle time should be around 3 - 5 minutes
- Total minigame duration should be 10 - 25 minutes
- Focus on quality more than quantity

#### Visual Design

- Muted Colours
- Placement Visualization
  - Clear indication on where each block would be placed
- Easy to recognize distinct shapes that could be recognized by a 2d image.
- Simple 3D models

#### Audio

- Background ambiance
- Interactive sounds

## Temporal Lobe

### Overview

For the Temporal Lobe game, we designed a simple memory restoration
challenge focused on sound association.

The player enters a memory chamber where sounds are played, and they must
select the correct object that matches the sound. This reflects the temporal lobe’s
role in auditory processing and memory recognition.

The core loop is simple:
**Hear → Choose → Validate → Repeat**

### Inspiration

Inspired by simple memory games like Simon Says and basic sound recognition
activities. The focus is on clarity, repetition, and learning through association
rather than complex puzzle mechanics.

<img width="207" height="170" alt="Screenshot 2026-03-08 112328" src="https://github.com/user-attachments/assets/10db11f4-d157-4e43-96e4-85aee39238e7" />

### Gameplay Mechanics

### Sound Association System

- A sound plays automatically at the start of each round
- The sound represents one object in the room
- Example sounds:
  - Dog bark
  - Piano note
  - Clock ticking
  - Phone ringing

#### Object Selection

- 3 to 5 objects are visible in the room
- Player selects one object using controller
- System checks if selected object matches the sound

#### Validation Logic

- If correct → proceed to next round
- If incorrect → play error sound and allow retry

### Win Condition

- Player completes all rounds successfully
- “Memory Restored” message appears

### Game Rules

- Only one correct object per sound
- Player must select the correct object to move forward
- Incorrect answers do not reset progress
- Sounds can be replayed using a button

### Difficulty

- Level 1
  - 3 objects
  - 3 rounds
- Level 2
  - 4 objects
  - 5 rounds
- Level 3
  - 5 objects
  - Faster sound playback

### User Experience

#### In-Game UI

- Round Counter (Example: 2/5)
- Replay Sound Button
- Clear visual glow on interactable objects
- Simple “Memory Restored” completion screen

### Feedback

- Correct Selection
  - Green glow on object
  - Pleasant confirmation chime
  - Slight object pulse animation
- Incorrect Selection
  - Red flash on object
  - Soft error tone
- Game Completion
  - All objects glow softly
  - Harmonious completion sound
  - On-screen message displayed

#### Controller Interactions

- Player points controller at object
- Trigger button selects object
- Raycast detects selected object
- Optional light haptic feedback on interaction

### Content Scope

#### Memory Restoration

- 1 memory room
- 3 difficulty tiers
- 5–10 minutes total gameplay
- 1 main manager script
- 1 object interaction script

#### Visual Design

- Soft purple and blue tones to represent the Temporal Lobe
- Floating or pedestal-based objects
- Clean, uncluttered environment
- Subtle glowing outlines for interactable objects
- Minimal distractions to keep focus on sound recognition

#### Audio

- Clear and distinct object sounds
- Soft ambient background sound
- Confirmation chime for correct answers
- Low tone for incorrect answers
- Harmonious completion sound

# Scenes of Brain Regions

## Cerebrum

<img width="25%" alt="Screenshot 2026-03-05 234641" src="https://github.com/user-attachments/assets/dc615464-5e56-4ce8-a6a3-c6763772a75e" />
<img width="25%" alt="Screenshot 2026-03-05 234748" src="https://github.com/user-attachments/assets/f79e8e62-afca-454d-868a-4ab35d2b2153" />

## Frontal Lobe

<img width="25%" alt="Screenshot 2026-03-05 234648" src="https://github.com/user-attachments/assets/02c3e0cd-f3ad-4800-8269-5fb3add920a8" />
<img width="25%" alt="Screenshot 2026-03-05 234811" src="https://github.com/user-attachments/assets/886e2b6f-5ba2-4da3-a2f5-aaa60f3a3392" />

## Parietal Lobe

<img width="25%" alt="Screenshot 2026-03-05 234702" src="https://github.com/user-attachments/assets/caa9bb10-7a46-4ba2-bf86-2adde85bda01" />
<img width="25%" alt="Screenshot 2026-03-05 234858" src="https://github.com/user-attachments/assets/7f773630-e391-46d3-ade8-35b2f6d4f4fa" />

## Occipital Lobe

<img width="25%" alt="Screenshot 2026-03-05 234654" src="https://github.com/user-attachments/assets/185f1e05-f5f7-43f2-be8f-b591903e2c56" />
<img width="25%" alt="Screenshot 2026-03-05 234835" src="https://github.com/user-attachments/assets/ac51a0e2-0ace-4f46-9ad2-405dec766f98" />

## Temporal Lobe

<img width="25%" alt="Screenshot 2026-03-05 234712" src="https://github.com/user-attachments/assets/607edcf6-104d-4ad6-9156-8c6c6933dcf3" />
<img width="25%" alt="Screenshot 2026-03-05 234918" src="https://github.com/user-attachments/assets/f7ef1f7c-cf82-4925-9f5d-579085fbebb3" />

# ID4 Plans

## Cerebrum Game

## Sensory Sorting Game (subject to change)

The Cerebrum is the largest part of the brain and within it is where the lobes are. The reasoning of this game is it uses skills from all four lobes.

The minigame of choice is called Sensory Sorting. The objective is to sort objects in their
respective containers. The challenge is the changing categories: the player only progresses if the
object gathered fits the specified category. Objects spawned are randomized, but one or two will
always fit the category. They can be anything from food to couches, but they can only spawn in
the dedicated minigame area. Objects outside the minigame can still be used as part of the game
to progress.

<img width="621" height="377" alt="Image" src="https://github.com/user-attachments/assets/12c14c15-5b7f-4e26-b8d1-daafd0fd73e9" />

## Gameplay Mechanics

- Draggable objects
  o Everything can be picked up or dragged.
- Dedicated play area (but not limited to)
  o The game will have its own space where the player can just stay and play. But
  they are not limited to staying in that area to progress; objects around the room
  can also be used to progress to promote exploration.
- Changing categories
  o Categories can change, and the frequency depends on the difficulty level.
  o Categories include:
  ▪ Color
  ▪ Shape
  ▪ Sound
  ▪ Size
  ▪ Weight
- How to win
  o Objects that fit the category will give points.
  o Each difficulty will have its own preset number of points to complete the game.
  o Once the goal point is reached, all the objects spawned will disappear. The game
  resets to its original state.

## Difficulty

Difficulty can range from:

- Number of items to find and sort
- Category combination
- Objects spawn around the room instead of just the play area
- Timer length

### User Experience

#### In-Game UI

- A timer that displays the time left until the game ends.
- A green and red circle text that displays the player’s points and the points needed to win.
- A text displaying the category
- An exit and reset button

#### Feedback

- Objects that are of correct category are highlighted when picked up or dragged
- Audio + colour + light cues for correct/incorrect objects
- Audio + colour + light cues for low time remaining

#### Controller Interactions

- Trigger Buttons
   Drag/Pick up objects
   Click exit or reset button
- Regular Locomotion
   Player can walk around to find objects
- Release Trigger
   Release objects to throw objects

### Content Scope

### Game

- 5 - 15 unique objects (used for all difficulties)
- Playtime should take around 5 minutes (+3 for each difficulty level)

#### Visual Design

- Visually appealing and contrasting text for display
- Particle effects for winning
- Low-poly 3D models

#### Audio

- Background music
- Interactive sounds

## ID3 Mini Milestones

|        |                                                                                                                                                                                                            |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MM-001 | Planning poker with group at first meeting of ID4 to go through requirements and issues to negotiate complexity and restructure any issues needed |
| MM-002 | Complete 3 peer reviews in the first week of ID4 to ensure members are on the right track and having their work reviewed       |
| MM-003 | Resolve other PR’s that did not make the feature freeze and are ready waiting to go for Wednesday's deadline for ID2 to pass   |
| MM-004 | Walk through role responsibilities with shadows to ensure all shadows are prepared in the case of an emergency or any role changes |
| MM-005 | Delete all branches from previous ID to ensure a clean slate and that all members are starting from the right point |
| MM-006 | Clean up Issue board and start fresh for ID4. Move any necessary issues that did not make it on ID2 to ID3 milestone and close any duplicates |
| MM-007 | Walk through ID3 hand-in as a group to see missed artifacts and hold members accountable for those who have not been participating. Then use this to plan ID4 and what the team needs to do moving forward|
| MM-008 |                                                                          |
| MM-009 |                                                                          |
| MM-010 |                                                                          |
