# Folder structure
In `VRGame/Assets/MVC` there are three separate folders - `Models`, `Views`, and `Controllers`. This is where you want to put your C# scripts for developing your feature.

In addition to this, there is a testing folder in `Assets/Tests`. Within this folder there are also separate folders for model, view, and controller. For each script you write, the corresponding test script should go in the identically named folder within `Tests`.


## Structure of feature code
When writing code for any sort of feature, split it into model, view, and controller components
- Model - should hold data needed by your feature, e.g. id numbers, scores, etc.
- View - should deal with things related to the view of your feature - this includes collisions. Should invoke the controller to change the model based on interactions within the game
- Controller - used to change things relating to the model's state in response to changes announced by the view.

As an example, here's how the C# files for the door prefab are set up. I will give a general overview of each file, not commenting on everything, but just things that I think are pressing or gave me trouble during development.

### Model - `Models/Scripts/DoorModel.cs`
```cs
/// <summary>
/// Model portion of the reusable door module. Data is stored here
/// </summary>
/// <remarks>
/// - doorId and targetDoorId, destinationSceneId must be set before calling Init(), targetDoorId must exist.
/// targetSceneId must exist in SceneChangerModel service's path collection
/// </remarks>

public class DoorModel : MonoBehaviour, IDoorModel {

```
This file includes a public class which inherits from the class `MonoBehavior` and implements the interface `IDoorModel`
- `MonoBehavior` is a unity class which offers functions such as `Start()`, `Awake()` and `Update()` that are used during runtime in a unity program. I will go over these later
- `IDoorModel` is an interface defined by me. You should make an Interface for each class you develop, as this reduces coupling between your class and any others that rely on it, and makes unit testing easier for reasons I'll touch on later
``` cs
    /// <summary>
    /// A static lookup table visible to all DoorModels. Used to Ensure that
    /// a door's `targetDoorId` actually exists
    /// </summary>
    private static Dictionary<int, IDoorModel> doorLookup;
```
Static instance variables in C# are visible to all object instantiations of the class they belong to. In this case, I'm using this static dictionary for error checking purposes. It ensures the ids for target doors actually correspond to existing doors
```cs
    /// <summary>
    /// Integer Id associated with this door.
    /// </summary>
    [SerializeField]
    private int doorId;

    /// <summary>
    /// Public accessor for door's id
    /// </summary>
    public int DoorId {
        /// <summary>
        /// Access the DoorModel's Id
        /// </summary>
        /// <remarks>
        /// Preconditions:
        /// - None
        /// Postconditions:
        /// - DoorModel's id is returned
        get {
            return doorId;
        }
        /// <summary>
        /// Set the id of this DoorModel
        /// Note: This is for unit testing purposes - the instance variables of MonoBehaviour
        /// scripts are usually set in a GUI window within the Unity editor
        /// </summary>
        /// <remarks>
        /// Precondintions:
        /// - value must be positive
        /// Postconditions:
        /// - DoorModel's `doorId` instance variable set to input value
        set {
            if (value < 0)
            {
                Debug.LogError("value passed to setDoorId is negative");
            }

            Assert.IsTrue(value >= 0, "doorId must be positive");
            doorId = value;
        }
    }
```
This is an instance variable of DoorModel which holds its unique id. It's good practice to keep instance variables private, defining separate getters and setters to access them.
- As you can see,  `doorId` uses the `SerializeField` attribute. For the most part, instance variable attributes relating to game objects will not be set within C# code, instead being set in Unity's Inspector window
<img width="618" height="609" alt="image" src="https://github.com/user-attachments/assets/7e1b3bb1-0cfe-4aa8-9c96-63725d9f3378" />

`[SerializeField]` makes it so the unity editor can access this value so you can change it here.

It may still be beneficial to allow these values to be set in code, so allowing access with getters and setters could be a good idea
In C# this can be done with properties
Here's an example of how I generally approached doing this
```cs
private var name //lowercase

public var Name //uppercase
{
	get 
	{
		return name; // NOTE LOWERCASE	
	}
	
	set
	{
		name = value; // NOTE LOWERCASE
	}
```
Define a separate variable from the private one, giving it getter and setter properties that act on the private variable. In the setter, the input is always defined as `value`.  You should do error checking within any setter you write to make sure the input value is valid.


```cs
    /// <inheritdoc/>
    public IDoorModel GetTargetDoor()
    {
        if (!doorLookup.ContainsKey(targetDoorId))
        {
            Debug.LogError("Target door does not exist");
        }
        Assert.IsTrue(doorLookup.ContainsKey(targetDoorId));

  
        IDoorModel target = doorLookup[targetDoorId];
        return target;
    }
```
Here is a method of DoorModel. 
- As you can see, instead of a full docstring there is just the tag `<inheritdoc/>`. This is because the docstring for this function is defined in `IDoorModel.cs`, which this class implements. It's good practice to do this so you don't have to copy and paste documentation everywhere.

There is also an example of multi-level logging here.  If the target door's key doesn't exist in the lookup table, `Debug.LogError()` is called with an error message
Unity has three types of logging functions
- `Debug.Log()`
- `Debug.LogWarning()`
- `Debug.LogError()`

There is also an assertion which is triggered if the `doorId` doesn't exist. Put assertions like this anywhere you expect some property to hold.

``` cs
    /// <inheritdoc/>
    public void Init()
    {
        // check fields to see if they have proper values
        if (doorLookup == null)
        {
            doorLookup = new Dictionary<int, IDoorModel>();
            Debug.Log("doorLookup dictionary created");
        }
        Assert.IsFalse(doorLookup.ContainsKey(doorId), "A doorModel with this ID already exists");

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
        Debug.Log("DoorModel Initialized");
    }
```
This is `DoorModel`'s Initialization function. It checks for errors within the instance variables (You must do this here even if you did it in any setters, as they values could have been set through unity's inspector window).
``` cs
    /// <summary>
    /// A `MonoBehaviour` function, called on the frame when a script is enabled, before
    /// any `Update()` functions are called. - Important to call on Start() instead of Awake(),
    /// as it depends on the existence of other elements.
    /// </summary>
    /// <remarks>
    /// Preconditions:
    /// - all that is required to run Init();
    /// PostConditions:
    /// - all side effects caused by calling Init();
    /// </remarks>
    private void Start()
    {
        Init();
    }
```
`Init()` is called within the `MonoBehavior` method `Start()`, which sets an object up when it is first instantiated. The startup logic is separated from `Start()`, as you can't call start within the testing scripts. The actual game will call `Start()`, but during unit testing you will call `Init().`


#### Testing - `Tests/MVC/Models/DoorModelTests.cs`
Here's a basic overview of how you would unit test this class.
Within the desired folder in unity, right click and create a new test script like this
<img width="960" height="540" alt="Screenshot_20260224_151458" src="https://github.com/user-attachments/assets/da34be62-c063-4bd3-944a-6c491d907e97" />




The unit tests will belong to the functions with `[Test]` above them
```cs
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



### View - `Views/Scripts/DoorView.cs`

```cs
[assembly: InternalsVisibleTo("Tests")]
/// <summary>
/// View portion of the reusable door module. Collisions are handled here
/// </summary>
/// <remarks>
/// - doorController is always non-null upon calling Init()
/// </remarks>
public class DoorView : MonoBehaviour, IDoorView
{
```
This file includes the assembly tag `InternalsVisibleTo("Tests")`
That is this class includes fields that we want to be able to access in the test scripts, but not during execution of the actual program

```cs
 /// <summary>
    /// This field exists because Unity can't serialize interfaces. A wrapper
    /// for doorController. Allows this field to be set from editor window
    /// in unity
    /// </summary>
    [SerializeField]
    private MonoBehaviour serializableDoorController;

    /// Controller portion of door module. The view portion will
    /// call methods of this.
    private IDoorController doorController;

    /// <summary>
    ///  Public accessor of the controller portion of the door module.
    /// </summary>
    internal IDoorController DoorController
    {
        /// <summary>
        /// Set the value of the DoorView's DoorController instance variable
        /// Note: This is for unit testing purposes - the instance variables of MonoBehaviour
        /// scripts are usually set in a GUI window within the Unity editor 
        /// </summary>
        /// <remarks>
        /// Preconditions:
        /// - `value` must be non-null
        /// Postconditions:
        /// - DoorView's `doorController` instance variable set to input value.
        /// </remarks>
        set
        {
            if (value == null)
            {
                Debug.LogError("value passed to setDoorController is null");
            }
            Assert.IsNotNull(value, "doorController cannot be null.");
            doorController = value;
        }
    }
```
The DoorView class includes a reference to the Controller portion of the feature. This should be private, only used within methods. You shouldn't be able to access the controller at all from the view.
This brings up a very important issue. This refernce to the controller is already set in the prefab within the inspector window. All references between internal segments of this feature are set there.


<img width="460" height="282" alt="image" src="https://github.com/user-attachments/assets/2735c896-0f4c-4e3c-8e57-18b90da67e74" />


In unit tests however, where you are testing each class individually, these references won't be set. Since the instance variable is private, they can't be accessed in code. This is where internal methods come in. As you can see above, the getters and setters for DoorController are defined in an `internal` accessor. This means only code within `DoorView` or any other code given permission can use these methods. Since we used
```cs
[assembly: InternalsVisibleTo("Tests")]
```
which references `Tests.asmdef`, files within the Tests directory will be able to access these internal methods. You can use these getters and setters to set the references to mocks in your unit tests


Aside from the internal method, note there is additionaly a second private accessor for DoorController which is of type monobehavior. This is used because interface types cannot be set in unity's inspector window, only objects. In the initialization function, the value of this serializable value is set to DoorController.
- This means you can both set the refernce manually in unit tests, or through the inspector window for actual program execution.

Another important thing that can be noted in DoorView is the use of wrapper interfaces

```cs
    /// <inheritdoc/>
    public void OnTriggerEnter(Collider other)
    {
        if (other == null)
        {
            Debug.LogError("Collider other is null");
        }
        Assert.IsNotNull(other, "Collider other can not be null.");

        IColliderWrapper colliderWrapper = new ColliderWrapper(other);

        OnTriggerEnterLogic(colliderWrapper);

    }
```
This method handles collision of other game objects with this door. Since `Collider` is a unity type, you can't mock out its return values for unit testing purposes. In situtations like this, you need to define a wrapper interface which holds the object, and allows you to access all needed information from it. 

```cs
/// <summary>
/// Wrapper for unity's `Collider` type. Allows functionality involving colliders to be mocked out for unit tests
/// </summary>
public interface IColliderWrapper
{
    /// <summary>
    /// Constructor for ColliderWrapper. Simply calls functions from collider.
    /// </summary>
    /// <param name="collider">A Unity collider object</param>
    /// <remarks>
    /// Preconditions
    /// - collider must be non-null
    /// Posconditiosn
    /// - internal collider reference set to input value
    
    // You can't have constructor signatures in interfaces for some reason
    //ColliderWrapper(Collider collider);

    /// <summary>
    /// Retrieve `IPlayerController` component if present in parent collider
    /// </summary>
    /// <returns>IPlayerController component present in parent collider</returns>
    /// <remarks>
    /// Preconditions:
    /// - None
    /// Postconditions:
    /// - IplayerController component in collider's parent returned if present, NULL otherwise
    /// </remarks>
    IPlayerController GetPlayerFromParent();

    /// <summary>
    /// Compares the collider's gameObject.tag to the input tag
    /// </summary>
    /// <param name="tag">tag to compare the collider's gameObject.tag to</param>
    /// <returns>true if the same, false otherwise</returns>
    /// <remarks>
    /// Preconditions:
    /// - None
    /// Postconditions:
    /// - Either true or false returned depending on whether tags strings are the same
    /// </remarks>
    bool CompareGameObjectTag(string tag);
}
```

And then the class:
```cs
/// <summary>
/// Wrapper for unity's `Collider` type. Allows functionality involving colliders to be mocked out for unit tests
/// </summary>
public class ColliderWrapper : IColliderWrapper
{
    /// <summary>
    /// Unity Collider object
    /// </summary>
    private Collider collider;

    /// <summary>
    /// Constructor for ColliderWrapper. Simply calls functions from collider.
    /// </summary>
    /// <param name="collider">A Unity collider object</param>
    /// <remarks>
    /// Preconditions
    /// - collider must be non-null
    /// Posconditiosn
    /// - internal collider reference set to input value
    public ColliderWrapper(Collider collider)
    {
        Assert.IsNotNull(collider, "collider must not be null");
        this.collider = collider;
    }

    /// <inheritdoc/>
    public IPlayerController GetPlayerFromParent()
    {
        return collider.GetComponentInParent<IPlayerController>();

    }

    /// <inheritdoc/>
    public bool CompareGameObjectTag(String tag)
    {
        return collider.gameObject.CompareTag(tag);
    }
}

```

Another important note, notice that `OnTriggerEnter()` ends by calling a different method `OnTriggerEnterLogic()`. This is because `OnTriggerEnter()` is a unity method which can't be called in editmode tests - which is what your unit tests are. Similar to `Start()` and `Awake()`, separate the actual functionality into a seperate method that can be tested.


#### Testing - `Tests/Views/DoorViewTests.cs`
Testing this class is a bit more complicated, since it has references to other classes. This is where NSubstitute comes in. Follow the guide written by Derek if you don't already have it installed in Unity.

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
- The classes you are mocking need to have interfaces - this is why you need an interface for every class you write

You can make it so calling functions of these mocks returns a specifc value
```cs
otherC.CompareGameObjectTag("MainCamera").Returns(true);
```
Here, I'm making this specific method with this specific argument return `true`, since that's what it needs to return for my test case to work properly. If you need a dependency class to give a certain value in your tests, do this.

### Controller - `Controllers/Scripts/DoorController.cs`
There isn't anything important in this portion that I haven't already gone over, so I won't point anything out in particular. This class holds a reference to the model portion, the state of which it modifies based on input from the view.


# VR Interaction

XRGrabInteractable will be used for anything that needs to be held, read into online documentation. By default, the player is able to adjust the held distance of an object via analog sticks, pressing forward to push the object and pressing backward to pull the object. 

For controller input regarding object scripts (ex: pulling the trigger on a held gun), use the generated C# class “XRIInputActions.” Its parent inputaction file (representing bindings to actions) can be found in the samples package (I can’t remember what the exact path is right now). For subscribing to inputaction events, you could write something like: 

using System.Collections; 

using System.Collections.Generic; 

using UnityEngine; 

using UnityEngine.InputSystem; 

using UnityEngine.XR.Interaction.Toolkit; 

using UnityEngine.XR.Interaction.Toolkit.Interactables; 

 

public class BallTest : MonoBehaviour { 

    private XRGrabInteractable grabInteractable; 

    private XRIInputActions inputActions; 

 

    private void Awake(){ 

        inputActions = new XRIInputActions(); 

    } 

 

    void Start(){ 

        grabInteractable = GetComponent<XRGrabInteractable>(); 

        if(grabInteractable != null){ 

            Debug.Log("We're good to go!"); 

        } 

    } 

 

    private void OnEnable(){ 

        inputActions.Enable(); 

        inputActions.XRIRightInteraction.UIPress.performed += OnTrigger; 

    } 

 

 

    private void OnDisable(){ 

        inputActions.XRIRightInteraction.UIPress.performed -= OnTrigger; 

        inputActions.Disable(); 

    } 

 

    private void OnTrigger(InputAction.CallbackContext context){ 

        if(IsHeld()){ 

            Debug.Log("Bam!"); 

        } 

    } 

 

    public bool IsHeld(){ 

        return grabInteractable.interactorsSelecting.Count > 0; 

    } 

} 

Movement for the player is handled in two ways: traditional analog movement via the left analog stick, and instant teleportation (blink) handled by pressing up on the right stick, aiming where you’d like to go, then releasing. Players are also able to make smooth, coarse turns by tilting the right stick left and right. 

In previous XR sample packages, pressing the A button (or equivalent) on the right controller makes the player jump. If this functionality is reimplemented in the future, please note that players can jump off of objects they are holding because they have rigid body components attached to them. This apparently can be fixed via collision layers. 


