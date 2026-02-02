# Team Members and Current Roles

<details>
<summary><strong>Team Members</strong></summary>

- Reynan Jr. Castro (rnc947) 
- Joseph Obeng (yui253) 
- Derek Wassill (ygi418) 
- Charles Gamboa (kgv201) 
- Purity Ochang (axb736) 
- Connor Hamelin (crh082) 
- John Thoms (gvr812) 
- Anish Bhagat (cyn482) 
- Antoinette Rubia (mar092) 
- Logan Fossenier (hzv143) 
- Leif Benson (xpr548) 
- Logan Loopkey (lol699) 

</details>


<details>
<summary><strong>Current Roles and Responsibilities</strong></summary>

[Roles_Responsibilities_Deliverable_1.pdf](https://github.com/user-attachments/files/24865054/Roles_Responsibilities_Deliverable_1.pdf)

Our team has discussed shadowing and are setting our shadowers for next deliverable. Joseph is shadowing Risk Manager, but we are yet to decide who will be shadowing the Build Master and Project Manager and Leads. 

__**Dev/Test role rotation will occur after ID1**__

</details>

# Deliverable 0 Retrospective

<details>
<summary> Retrospective </summary>

[ID0_Retrospective.pdf](https://github.com/user-attachments/files/24999885/ID0_Retrospective.pdf)


</details>

# Current State of System

<details>

<summary><strong>Current State of System ID1</strong></summary>

[CurStateOfSystem_ID1.pdf](https://github.com/user-attachments/files/24999258/CurStateOfSystem_ID1.pdf)


</details>


# Overall Team Sprint Requirements ID1

<details>

<summary><strong>Overall Team Sprint Requirements ID1</strong></summary>

[ProjectSprint_Requirements_ID1.pdf](https://github.com/user-attachments/files/24999079/ProjectSprint_Requirements_ID1.pdf)

</details>

# Architecture and Design

<details>
<summary> Architecture and Design, and Architecture Spike Prototype findings </summary>

[ArchitectureAndDesign.pdf](https://github.com/user-attachments/files/25000172/ArchitectureAndDesign.pdf)

</details>


# Testing Strategy & Multi-Level Testing Approach
<details>
<summary><strong> Testing Strategy & Multi-Level Testing Approach </strong></summary>

[Testing Strategy & Multi-level Approach.pdf](https://github.com/user-attachments/files/24992753/Testing.Strategy.Multi-level.Approach.pdf)

 
</details>


# Logging Hooks

<details>
<summary> Logging Hooks Doc </summary>

[Logging Hooks.pdf](https://github.com/user-attachments/files/24999929/Logging.Hooks.pdf)


</details>


# Test Cases & Test Matrices
<details>

<summary><strong> Test-Cases and Matrices </strong></summary>

[Test-Cases & Matrices.pdf](https://github.com/user-attachments/files/24997214/Test-Cases.Matrices.pdf)

<summary><strong> Functional Matrix </strong></summary>

[Functional_Matrix_ID1.pdf](https://github.com/user-attachments/files/24998563/Functional_Matrix_ID1.pdf)

<summary><strong> Non-Functional Matrix - UNIT </strong></summary>

[NonFunctionalUNIT_ID1.pdf](https://github.com/user-attachments/files/24998705/NonFunctionalUNIT_ID1.pdf)

<summary><strong> Non-Functional Matrix - INTEGRATION </strong></summary>

[NonFunctionalINTEGRATION_ID1.pdf](https://github.com/user-attachments/files/24998736/NonFunctionalINTEGRATION_ID1.pdf)

As a result of the stated requirements for this project being very loose outside of the few guidelines outlined by our stakeholder, the majority of our current concrete tests for the functional requirements of the project reflect this. They are very broad, high-level tests which mostly amount to ensuring our stakeholder is satisfied with our work. That these general requirements are satisfied will of course be regularly verified with Dr. Kim throughout our development of the game.

At this stage in development we know that we want our game (tentatively titled *VRGame*, or *Brain Game 3000*) to be a collection of educational mini-games related to the processes of various parts of the human brain. We have many ideas for mini-games related to the different components of the brain, and as we narrow these down we can outline more specific tests for our functional requirements.


These initial functional tests align closely to the user stories that can be found in the ID1 Sprint Requirements
## Broad Functional Tests
- Verify that outlined plan for game places sufficient emphasis on mental wellness 
- Verify that game adequately appeals to high-school students (aged 18-34) (Possibly find testers for feedback at some point)
- Verify that mini-games are not overly challenging - wide accessibility
- Verify that each mini-game is directly related to some portion of the brain
- Verify that each mini-game has teaching component related to associated brain segment
- Verify that mechanics of minigames align with functionality of part of brain they are associated with
- Ensure 3D-brain model visually differentiable by lobe
- Verify that anatomical level-of-detail of brain model appropriate for high-school level
- Verify that game content is sufficiently unique from project developed by UofT team
- Verify game is fully compatible with Meta Quest 3 headsets
- Ensure design of game minimizes motion-sickness


## Non-Functional Tests
As of now we are finalizing getting our model view controller architecture set up, and most development work this deliverable has gone into the creation of spike prototypes so that our team can gain a better understanding of how VR development in unity works.

The general skeleton for the Non-functional test matrices are included here - they will be separated between *unit* and *integration* tests.
- Within the unit tests, each test will fall under three categories, *model*, *view*, or *controller* - the three main portions of our chosen architecture. Within these categories there will be subcategories, such as "player movement" under the controller section. Tests associated with each subcategory will be put next to their field on the x-axis

- The structure of the integration test matrix will be a bit looser, as this involves the interaction between differ
As a result of the stated requirements for this project being very loose outside of the few guidelines outlined by our stakeholder, the majority of our current concrete tests for the functional requirements of the project reflect this. They are very broad, high-level tests which mostly amount to ensuring our stakeholder is satisfied with our work. That these general requirements are satisfied will of course be regularly verified with Dr. Kim throughout our development of the game.

At this stage in development we know that we want our game (tentatively titled *VRGame*, or *Brain Game 3000*) to be a collection of educational minigames related to the processes of various parts of the human brain. We have many ideas for minigames related to the different components of the brain, and as we narrow these down we can outline more specific tests for our functional requirements.


These initial functional tests align closely to the user stories that can be found in the ID1 Sprint Requirements
## Broad Functional Tests
- Verify that outlined plan for game places sufficient emphasis on mental wellness 
- Verify that game adequately appeals to high-school students (aged 18-34) (Possibly find testers for feedback at some point)
- Verify that minigames are not overly challenging - wide accessibility
- Verify that each minigame is directly related to some portion of the brain
- Verify that each minigame has teaching component related to associated brain segment
- Verify that mechanics of minigames align with functionality of part of brain they are associated with
- Ensure 3D-brain model visually differentiable by lobe
- Verify that anatomical level-of-detail of brain model appropriate for high-school level
- Verify that game content is sufficiently unique from project developed by UofT team
- Verify game is fully compatible with Meta Quest 3 headsets
- Ensure design of game minimizes motion-sickness


## Non-Functional Tests
As of now we are finalizing getting our model view controller architecture set up, and most development work this deliverable has gone into the creation of spike protypes so that our team can gain a better understanding of how VR development in unity works.

The general skeleton for the Non-functional test matrices are included here - they will be separated between *unit* and *integration* tests.
- Within the unit tests, each test will fall under three categories, *model*, *view*, or *controller* - the three main portions of our chosen architecture. Within these categories there will be subcategories, such as "player movement" under the controller section. Tests associated with each subcategory will be put next to their field on the x-axis

- The structure of the integration test matrix will be a bit looser, as this involves the interaction between different components. The type of inter-component interaction should be specified on the y-axis, with the associated tests put on the x-axis next to it.


</details>

# Manual Test Structure

<details>
<summary><strong> Manual Test Structure Documentation </strong></summary>

Since this kind of VR application involves a level of interactivity such that the functionality can't be fully covered with automatic testing alone, we will be making heavy use of manual testing.

To structure these manual tests in a clean, reproducible way, we will write them using Gherkin syntax.

Gherkin is part of a larger software system called cucumber which allows automated tests to be written in plain English, allowing tests to be written by a broader amount of people. We aren't going to be using that, but the syntax will still be useful for our purposes.

# Gherkin Test Syntax

## Keywords
- `Feature`
- `Rule`
- `Example`
- `Given`, `When`, `Then`, `and`, `But`
- `Background`
- `Scenario Outline`

### *Descriptions*
Free form descriptions can be written underneath any keywords written above, as long an no lines start with keyword

### `Feature`
Starts with this keyword, followed by text that provides a description. `Feature` is a description of what the software is supposed to do.
- Not for testing purposes, allows you to add documentation on requirements. 
- Ends when you start a new line with another keyword.


### `Rule`
Represents one 'business rule' that needs to be included.


## Writing a Gherkin Test
Written in the general form `Given` , `When`, `Then`, `And`, `But`


### `Given`
- Describes system context before the user starts interacting with it. Can have more than one `Given` step

### `When`
An action step, describes an event. Either triggered by another system or a user interacting with it. Recommended to only have one per test


### `Then`
Outcome steps. Describe what we want the system to do so that it can be compared to how the system actually performs in practice.

### `And`,` But`
If there are several of the above steps listed above per test, use these to connect them.

### `Background`
Allows you to add more context to scenario in a feature.
- Can only have one background step for each feature.

### `Scenario Outline`
Contains an examples section. Steps are read like a template. Outlines runes once for each row of the example section except for the header row.


## Example
features/withdrawing-cash.feature

```
Feature: Withdrawing cash

Rule: Customers cannot withdraw more than their balance

Scenario: Successful withdrawal within balance
	Given Alice has 234.56 in their account
	When Alice tries to withdraw 200.00
	Then the withdrawal is successful    
	
Scenario: Declined withdrawal in excess of balance
	Given Hamza has 198.76 in their account
	When Hamza tries to withdraw 200.00
	Then the withdrawal is declined
```

#### Full Documentation
https://cucumber.io/docs/gherkin/reference

</details>

# Reports

<details>
<summary> Inspection Reports </summary>

[Inspection_Reports_Deliverable_1.pdf](https://github.com/user-attachments/files/24952110/Inspection_Reports_Deliverable_1.pdf)

</details>

<details>

<summary> Bug Report Outine </summary>

[Bug_Report_Outline_ID1.pdf](https://github.com/user-attachments/files/24952142/Bug_Report_Outline_ID1.pdf)


</details>

# Spike Prototype Documents

<details>

<summary> Spike Prototype Documentation and Instructions</summary>

[ID1 E2E Spike - In-progress.pdf](https://github.com/user-attachments/files/24999145/ID1.E2E.Spike.-.In-progress.pdf)


</details>



# UI Mockups

<details>

<summary> UI Mockup Docs </summary>

[Mockups.pdf](https://github.com/user-attachments/files/24999907/Mockups.pdf)


</details>


# Risk Management

<details>
<summary> Risk Document </summary>


[ID1 - Risk Document.pdf](https://github.com/user-attachments/files/24999116/ID1.-.Risk.Document.pdf)


</details>


# Communication with Client

<details>
<summary> Client Meeting </summary>

[Client_Meeting_Documentation_ID1.pdf](https://github.com/user-attachments/files/24953800/Client_Meeting_Documentation_ID1.pdf)


</details>

# Mini Milestones for ID2

<details>
<summary> Mini-milestones Document</summary>

[Mini_Milestones_ID2_ID1handin.pdf](https://github.com/user-attachments/files/25000869/Mini_Milestones_ID2_ID1handin.pdf)


</details>


# Group Logs
<details>
<summary> Meeting Log </summary> 

[Meeting_Log_Deliverable_1.pdf](https://github.com/user-attachments/files/24953379/Meeting_Log_Deliverable_1.pdf)


</details>

<details>
<summary> Activity Log </summary>

[Activity_Log_ID1.pdf](https://github.com/user-attachments/files/25000134/Activity_Log_ID1.pdf)


</details>

<details>
<summary> AI Use Log </summary>

[AI_Use_Log_ID1.pdf](https://github.com/user-attachments/files/25000004/AI_Use_Log_ID1.pdf)


</details>

# Learning Hub
<details>
<summary> Summary </summary>
Attached below are links that our team has shared with one another along with descriptions of how they are relevant to our project. Our team shares content with one another via our Discord chat in a text channel called important-links. This has allowed us to document our learning and findings and valuable sites and share them with others. This has been extroardinarily handy as our project requires switching of roles and for our members to catch up where the other members have left off. 
</details>

<details>
<summary> Learning Links </summary>

https://blog.devgenius.io/model-view-controller-mvc-pattern-in-unity-4ec9061dd0c

https://sketchfab.com/3d-models/3d-brain-anatomy-36870e0970f044a8957b0af3a180a7eb

https://github.com/github/gitignore/blob/main/Unity.gitignore

https://choosealicense.com/

https://unity.com/products/unity-student

https://www.youtube.com/watch?v=XGWpFCuYzV0

https://www.youtube.com/watch?v=QXiR_GHQ5U0

</details>




_Last updated: Feb 1, 2026_