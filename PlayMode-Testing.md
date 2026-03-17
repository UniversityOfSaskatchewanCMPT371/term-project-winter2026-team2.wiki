They way we have our `monobehavior` classes set up makes this a bit messy, but this doc will show how to set up playmode tests for integration testing and how to get around a lot of issues that may pop up.

Playmode tests differ from editmode tests in that they use unity's actual runtime logic during execution of the test case methods. Editmode tests just run the tests individually as regular C# scripts.

Because of this, something very important you need to keep in mind while writing playmode tests is frame advancing. 

To advance a frame in a playmode test, use 
```cs
yield return null;
```
This will cause unity's logic to advance a frame, meaning it will call update() or start() on all applicable game objects.
- So, rather than calling `init()` explicitly like you would for an editmode test, you can just call `yield return null`, which will then cause `Start()` to automatically be called.


Within the sub-folder for the module your testing within the Tests folder, make a new test assembly folder. Call it 'PlayMode'

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/e247c593-6765-4371-b055-a6a8171811f2" />

Make sure you set up the asmdef inside correctly, adding all of the necessary references

<img width="600" height="900" alt="image" src="https://github.com/user-attachments/assets/36745c0b-e569-4897-8da5-2f68ebb6da32" />

**In testrunner, make sure your tests are actually in the playmode section. If your asmdef isn't set up correctly, they may be in editmode**

PlayMode methods use the identifier `[UnityTest]` rather than `[Test]`.

Here's a small example
```cs
    [UnityTest]
    public IEnumerator Instantiation()
    {
        // Use the Assert class to test conditions
        GameObject go = new GameObject();
        DoorController doorC = go.AddComponent<DoorController>();

        // real door model   
        DoorModel doorM = go.AddComponent<DoorModel>();
        ISceneChangerController sceneC = Substitute.For<ISceneChangerController>();
        Assert.NotNull(doorC);

        doorC.DoorModel = doorM;
        doorC.SceneChangerController = sceneC;

        // instead of calling Init(), yield return null. This skips a frame, will call awake.
        yield return null;
        // no assertion triggered, meaning it worked

        doorM.ResetDoorLookup();
        UnityEngine.Object.DestroyImmediate(go);
        yield return null;
    }
```
Above is an integration test of the door's controller and model portions. As such, the SceneChangerController
reference is still mocked out, since its not the focus. The controller and model are both real objects.

There are some important issues that stem from this that you need to keep in mind.
### Issue 1: Classes that use `Awake()`
`Awake()`, which works sort of like a constructor for a class in unity's runtime logic, differs slightly from `Start()` in that it's called the moment the object is instantiated, rather the frame immediately following. This means that you won't be able to set instance variables of the class before its initialization function is called.
Consider this example.

`DoorModel.cs` uses `Awake()` rather than start
```cs
private void Awake()
{
	// Invoking Init() in Awake() allows the doorId
	// to be added to the dictionary before model.GetTargetDoor()
	// gets invoked by 'loadingScene.Completed' event.
	// Preventing errors from occuring when model.GetTargetDoor() yields 'Target door not found'
	Init();
}
```
This means that `Init()` will be called the moment you create a `DoorModel` object in playmode. A big issue here is that `Init()` does some error checks based on values present in its instance variables
```cs
public void Init()

{
	// check fields to see if they have proper values
	if (doorLookup == null)
	{
		doorLookup = new Dictionary<int, IDoorModel>();
		Debug.Log("doorLookup dictionary created");
	}
	Assert.IsFalse(doorLookup.ContainsKey(doorId), $"A doorModel with this ID: ${doorId} already exists");

	if (doorId < 0)
	{
		Debug.LogError("doorId must be positive");
	}
	Assert.IsTrue(doorId >= 0, "doorId is not positive");

	if (targetDoorId < 0)
	{
		Debug.LogError("targetDoorId must be positive");
	}
	Assert.IsTrue(targetDoorId >= 0, "target doorId must be positive");



	//check if destination scene exists
	if (!Enum.IsDefined(typeof(SceneEnum), destinationSceneId))
	{
		Debug.LogError("Invalid destination scene id. Not in enum");
	}
	Assert.IsTrue(Enum.IsDefined(typeof(SceneEnum), destinationSceneId));

	doorLookup[doorId] = this;
}
```
Importantly, it uses a static dictionary, `doorLookup`, which is visible by every single `DoorModel` object. `Init()` getting called on a freshly instantiated object will just cause default values to be put into this dictionary. This means that every `DoorModel` you create in your tests will just add it's id, 0, to the dictionary. Since duplicates are checked for, this will cause errors. That means you have to do this.
```cs
DoorModel doorM = go.AddComponent<DoorModel>();
doorM.ResetDoorLookup();
doorM.DoorId = 1;
doorM.Init();
doorC.DoorModel = doorM;
```
Instantiate the object, clear the static dictionary, set the instance variables, and then manually initialize it. This looks really stupid, but it's the only real way to accurately represent how this works in the actual game, where instance variables will always be set before an object is initialized. (in the editor view window).


# Issue 2: Async Operations
If you are testing a method that uses an async operation, you need to 100% make sure that it is complete before the test method exits. Otherwise, that async operation will persist into the next tests that run, and may cause very hard to track errors.
```cs
doorC.OnPlayerEnter(playerMock);
// trigger debounce should be true, to stop entrance logic from triggering multiple
// times
Assert.IsTrue(doorC.TriggerDebounce);

// let finished event be detected
while (doorC.TriggerDebounce)
{
	yield return null;
}
```
`OnPlayerEnter()` has an async operation within it. When it is completed, `TriggerDebounce` is set to false. What I'm doing here is advancing a frame in a loop until `TriggerDebounce` is false, which indicates the async operation is complete and this test can be completed.  


If you have tests that work on some machines and not others, or only work when ran individually but not when all tests are run at once, one of the above two issues are likely culprits.


### Issue 3: `[SetUp]`
You can't use it in PlayMode. It will advance a frame forward, meaning that `Start()` will get called before you can set any of the instance variables. You need to manually instantiate the objects in every test so you can set their values and manually advance a frame forward with `yield return null`.