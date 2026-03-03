# Test Strategy
## Unit testing
Development team responsibility - 3 unit tests per feature commit (about method size)
Unit testing at the class and method level will strengthen confidence that individual pieces of the system work as is expected.
*Mock out any dependency classes (instance variables that are references to other classes) that are not the class that is being tested*
Pre/Post conditions
- Should directly relate to pre- and post- conditions - test valid pre-conditions, make sure tests that don't fulfill preconditions are properly caught/handled (likely from liberal assertion use within implementation)
- For tests that relate to valid preconditions, make sure the post conditions of the method are fulfilled
History Properties


## Integration Testing


# Test Plan
## Unit Tests
This responsibility lies with the dev team.
- There should be about 3 test cases per feature commit, so each feature commit should be about the size of a class's method.
- When testing a method, make sure you cover every possible path that can be taken (full branch coverage) and check foreseeable conditions that will lead to errors (e.g. a null reference passed as an argument)

Here's a basic overview of how you would unit test a class.  
The script for your class will be within `VRGame/Assets/Scripts`
Put the corresponding test script in `VRGame/Assets/Tests`
- This folder should be structured identically to `Scripts` , so put the test file for your script in the same place within `Tests`
Within the desired folder in unity, right click and create a new test script like this  
![Screenshot_20260224_151458](https://github.com/user-attachments/assets/da34be62-c063-4bd3-944a-6c491d907e97)
The unit tests will belong to the functions with `[Test]` above them
```
    [Test]
    public void SetDoorId()
    {
        GameObject go = new GameObject();
        DoorModel door = go.AddComponent<DoorModel>();

        door.DoorId = 1;
        door.Init();

        Assert.AreEqual(door.DoorId, 1);

        door.ResetDoorLookup();
        Object.DestroyImmediate(go);
    }
```
Instantiate a new `GameObject()`, then add a component with you class's type to it. Then, make sure some property holds with assertions.
- If you have a static data structure in your class, make sure you define a function to delete it. It will persist between test functions, which you likely don't want.

## Mocking
When unit testing a class, you need to use mocking with NSubstitute. This will ensure the tests of the class aren't affected by a dependency class in any way.


### Example
```cs
 [Test]
    public void OnTriggerEnter_Player()
    {
        GameObject go = new GameObject();
        DoorView doorV = go.AddComponent<DoorView>();

        IDoorController doorC = Substitute.For<IDoorController>();
        doorV.DoorController = doorC;

        doorV.Init();

        // create improperly set up collider; has MainCamera tag but not IPlayerController component in
        // it's gameObject parent. This should cause an error
        IColliderWrapper otherC = Substitute.For<IColliderWrapper>();
        otherC.CompareGameObjectTag("MainCamera").Returns(true);

        // playerController getPlayerFromParent will return
        IPlayerController pMock = Substitute.For<IPlayerController>();
        otherC.GetPlayerFromParent().Returns(pMock);


        doorV.OnTriggerEnterLogic(otherC);
        // this log lets us know it worked
        LogAssert.Expect(LogType.Log, "Player collision handled");
    }
```

As you can see, everything that is not the DoorView is instantiated through `Substitute.For<x>`. This is a mock, and you need to do this if you want to actually unit test your class - it removes any possibility of the functionality of a dependency class affecting your tests.
- The classes you are mocking need to have interfaces - this is why you need an interface for every class you write. If it is a unity class, create a wrapper interface/class that holds the unity type, give accessor functions for the needed methods of the unity type.
You can make it so calling functions of these mocks returns a specific value
```cs
otherC.CompareGameObjectTag("MainCamera").Returns(true);
```
Here, I'm making this specific method with this specific argument return `true`, since that's what it needs to return for my test case to work properly. If you need a dependency class to give a certain value in your tests, do this.


# Test Matrix
