
## Unit testing
Development team responsibility - 3 unit tests per feature commit (feature commits should be about method size). It is good practice and preferable to develop test cases for methods before they are implemented - this system makes heavy use of interfaces, so you should already know at a high level how the methods you are implementing work.

Unit testing at the class and method level will strengthen confidence that individual pieces of the system work as is expected. This is because the tests should directly relate to the informal (and formal if applicable) specifications of the class and methods.
*Pre- & Post-conditions*
- Should directly relate to pre- and post- conditions - test valid pre-conditions, make sure tests that don't fulfill preconditions are properly caught/handled (likely from liberal assertion use within implementation)
- For tests that relate to valid preconditions, make sure the post conditions of the method are fulfilled


*Mock out any dependency classes (instance variables that are references to other classes) that are not the class that is being tested using NSubstitute. This will ensure that the results of the unit tests are not affected by any classes other than the one you are currently testing.*

Examples - Assets/Tests, then any of the subfolders named `EditMode`


## Integration Testing
A significant portion of our integration testing will focus on interaction of MVC elements within some specific feature. For example a door, a room, or a specific mini-game.

These will be play-mode tests, meaning they use unity's actual runtime logic. This differs from edit-mode, which only tests individual classes and methods.

*Within each individual MVC component*
- You should have some tests for just the specific components. If any method uses a unity type (e.g. a collider) that would have been mocked out in unit testing, you should now test this method with an actual collider object. Cover all of the same cases as the unit tests (preconditions met and not met, validate post-conditions)

*Component Interaction*
Since in the way we have our MVC components set up -
- View has access to the controller
- Controller has access to Model
You should have tests that correspond to both View-Controller interaction and Controller-Model interaction. Create explicit tests for each method both ways, again, testing valid/invalid pre-conditions, verifying post conditions.

This will build confidence that our system works properly at the level of individual features, since we are verifying that our informal requirements hold.

Examples: Assets/Tests, Folders labelled `PlayMode`

*Inter-Component Interaction*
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
*DO NOT DO THIS IN A METHOD THAT IS CALLED EVERY FRAME (i.e. within update).*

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