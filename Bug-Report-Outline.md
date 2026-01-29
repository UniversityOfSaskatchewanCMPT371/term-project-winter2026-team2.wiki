If a bug is found, reports should be created following this general guideline

## 1: Summary of Bug
Give a basic summary of the bug. Where it occurs, and how its behavior differs from the intended functionality. Indicate the perceived severity of the bug as well.

## 2: Generalize case
If possible, find the specific context in which the bug occurs. This would include the current state of the system, and any series of actions that need to be made in order to produce the unintended behavior.

### 2.1: Isolate
Run multiple controlled tests on the behavior. These should be standardized in some way, either through automated tests or well structured manual tests depending on whichever makes more sense.


### 2.2: Reproduction
State if you were able to reproduce the unintended behavior. If you find a bug you should try to reproduce the behavior multiple times.

## 3: Compare to other versions
If the functionality that the bug is associated with exists in previous versions, test those as well. See if the bug is something that was introduced in updates to the feature, or if it is something that has always existed.


After this structured exploration of the unintended functionality is carried out, an issue should be created following these guidelines. If there is time and the bug is severe enough, steps should be carried out to remove it on a hotfix branch. Reviews should be carried out on the fix afterwards.