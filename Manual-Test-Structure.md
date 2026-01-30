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