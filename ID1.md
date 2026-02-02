# Team Members and Current Role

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

__**Dev/Test role rotation will occur after ID1**__

</details>

# Testing Strategy & Multi-Level Testing Approach
<details>
<summary><strong> Testing Strategy & Multi-Level Testing Approach </strong></summary>

[Testing Strategy & Multi-level Approach.pdf](https://github.com/user-attachments/files/24992753/Testing.Strategy.Multi-level.Approach.pdf)

 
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


# Risk Management

<details>
<summary> Top 10 Risks </summary>

-> top 10 doc here

</details>


# Communication with Client

<details>
<summary> Client Meeting </summary>

[Client_Meeting_Documentation_ID1.pdf](https://github.com/user-attachments/files/24953800/Client_Meeting_Documentation_ID1.pdf)


</details>


# Group Logs
<details>
<summary> Meeting Log </summary> 

[Meeting_Log_Deliverable_1.pdf](https://github.com/user-attachments/files/24953379/Meeting_Log_Deliverable_1.pdf)


</details>

<details>
<summary> Activity Log </summary>

-> doc here

</details>

<details>
<summary> AI Use Log </summary>

-> doc here

</details>


_Last updated: Jan 27, 2026_