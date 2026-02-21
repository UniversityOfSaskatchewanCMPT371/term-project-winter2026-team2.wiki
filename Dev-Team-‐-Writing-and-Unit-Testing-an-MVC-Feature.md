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
Static instance variables in C# are visible to all object instantiations of the class they belong to. In this case, I'm using this static dictionary for error checking purposes. It is used to make sure that the target door this door is referring to actually exists.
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
		lowercase = value;
	}
```
Define a separate variable from the private one, giving it getter and setter properties that act on the private variable. In the setter, the input is always defined as `value`.  You should for sure do error checking within any setter you write to make sure the input value is valid.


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
`Init()` is called within the `MonoBehavior` method `Start()`, which sets an object up when it is first instantiated. The startup logic is separated from `Start()`, as you can't call start within the testing scripts. The actual game will call `Start()`, but during unit testing you will call `Init().