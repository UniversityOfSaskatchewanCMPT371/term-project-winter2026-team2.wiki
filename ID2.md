# Current State of System

### Main hub

The core user facing component in our project is the main hub.

Unity packages such as the XR Device Simulator, XR Device Controller and XR Interaction Toolkit Starter Assets were installed and utilized.

- The XR Device Simulator was added to scene hierarchy to help simulate VR headset and controller movement plus interactions to test gameplay on computer with keyboard and mouse inputs
- The XR Device Controller was used to manage the actual VR hardware input (e.g., head tracking and controller movements and interactions).
- The Starter Assets package provided pre-configured locomotion systems and prefabs (such as XR Origin VR camera to track player movements within the game) that have pre-configured interaction scripts attached to them already.

In this scene, the player is transported in the middle of the room with an upfront view of a spinning, interactive 3D brain model. Along the curved wall are six portals, each a different colour corresponding to a specific brain region.

Though not integrated yet (we have a door module that handles player teleportation across scenes to be integrated in ID3), when the player interacts with a portal, they are to be teleported from the main hub scene to the scene representing that brain region. The same way goes for when the player 'clicks' on a brain region, they are also to be teleported to another scene representing that brain region.

https://github.com/user-attachments/assets/eca1f98b-1c16-4fb0-a270-5263957ce1fc

The video shown below shows the ScaleOnHover System implemented on the 3D brain model where each region of the brain scales up by 1.25 times its size on player hover.

https://github.com/user-attachments/assets/fc8db4ab-ed51-4953-a966-cf24af67142e

This hub will eventually support the tooltip functionality currently in
development for ID3 where hovering on sections of the brain will allow
information to be given to the user. <br>

<img width="85%" height="auto" alt="image" src="https://github.com/user-attachments/assets/305cc073-4210-4670-9709-ff553a5da4df" />

Development on functionality for changing scenes through doors is complete, but has yet to be fully integrated with our main hub.

Here is a sample video from one of the headsets

https://github.com/user-attachments/assets/ca09bbbd-9eb8-4f72-abfd-dc46cb860450

# Current Roles and Responsibilities

### Development Team

- Antoinette Rubia (mar092)
  - Anish Bhagat (cyn482)
  - John Thoms (gvr812)
  - Leif Benson (xpr548)
  - Logan Fossenier (hzv143)

### Test Team

- Derek Wassill (ygi418)
  - Charles Gamboa (kgv201)
  - Connor Hamelin (crh082)
  - Joseph Obeng (yui253)
  - Purity Ochang (axb736)
  - Reynan Jr. Castro (rnc947)

#### Project Manager

- Logan Loopkey (lol699)

#### Build Master

- Purity Ochang (axb736)

#### Risk Manager

- Logan Fossenier (hzv143)

## Shadowing

**Dev Team Lead:** Logan Fossenier (hzv143)\
**Test Team Lead:** Charles Gamboa (kgv201)\
**Build Master:** Connor Hamelin (crh082)\
**Risk Manager:** Joseph Obeng (yui253)\
**Project Manager:** Reynan Jr. Castro (rnc947)

## Pair Programming Pairs

- Antoinette - Derek
- Logan F - Charles
- John - Purity
- Anish - Joseph / Reynan Jr.
- Leif - Connor

# ID1 Retrospective

**What went well?**
What went well for us in ID1 was the contribution and ambition from our members. We
have consistently held meetings twice a week (Tuesdays and Thursdays) and we have on
average 10 or 12 members show up every time. Those are great numbers that we are very
proud of, and we think this is important for our success in this course. As well, we have had great
communication with our Stakeholder. Expectations are clear, and
tasks/concerns/timelines are all transparent and well known amongst both parties. Also, our
team has done a great job treating one another with respect and working well as a team. Lastly, our team did a great job powering through and getting a lot of work
done despite not achieving perfect completion.

**What went less well?**
Though team communication and engagement were good, it could have been better. There
are a couple members who we would like to see more efforts from, and we will see how that pans out in
the next deliverable. We worked very last minute and struggled to get things done sooner
rather than later. Unavailabilty and this late start led to a lot of cramming and we left a lot on the table incomplete. Overall, we underestimated the project demands, expectations, and what
completeness would entail.

**What do we want to try next?**
We want to try doing daily standups to make sure everybody is involved consistently. We're not going to be super strict on check-in content, but it will make sure people are keeping the group updated with what they are working on. This is also good for keeping
people accountable. Further we would like to get feedback from our primary stakeholder to know what
they think of our progress at the end of ID2.

**What puzzles us?**
The big thing puzzling us at this point is the new tech stack. This has caused
plenty of initial hiccups and time sinks. Having to learn new things has delayed our progress, but the learning is welcome. These are surmountable hiccups and we are ready to tackle for the next ID.

# Tech Stack

The biggest things to be aware of are:

- we are developing in the Unity 2022 LTS version
- our packages are almost entirely the XR suite for (out of the box) AR/VR functionality
- multi level logging is Unity's Debug.Log (Error/Warning)
- mocking is NSubstitute
- CI/CD is provided by GameCI

<img width="85%" height="auto"  alt="techstack" src="https://github.com/user-attachments/assets/2faa0feb-f310-4d14-bbf1-a5385f16588b" /><br>
[Tech Stack.pdf](https://github.com/user-attachments/files/25535833/Tech.Stack.pdf)

# Communication with Stakeholder

### In person

**Date:** February 11th, 2026\
**Time:** 10:00am-11:00am\
**Location:** In person @ Murray Library\
**Attendees:** Dr. Soo Kim, Logan Loopkey

**Major Items Discussed:**

We met so I could grab the VR headset from Soo and be able to discuss the project in person. Our discussion mostly consisted of what our overall vision and plan with the project is and we discussed the functional requirements that need to be met for this to happen. I presented our plan and goals with the stakeholder for this sprint, the next, and the overall completion. We also discussed availability during the break and planned everything we needed prior to it. We ensured we were set up and addressed all major concerns but would still be able to reach out if need be. There were no functional requirements that were needing to be changed at that time, but the procedure of how to do propose any changes was shared. We further discussed the future of their project beyond our involvement and what that would look like and entail. We also discussed any questions we had such as license, and we are going with MIT. Soo is hopeful of expanding on this project and having other parts of the body be explored the same way we are doing with the brain. She is hopeful to use this project as an example and help future groups to get inspiration and learn from. We discussed proper use and care of the headset, and using proper documentation if any other members are going to be needing to borrow it. We fortunately had a moment to discuss with one another what brought each other to be in the positions we are in and was nice to get to know the stakeholders desires, motivations, and involvement with the overall project allowing me to gain a strong grasp of what the stakeholder is truly looking for.

### Remote

**Date:** Continuous every Tuesday and other times if needed
**Time:** asynchronous\
**Location:** Remote Via Email\
**Attendees:** Dr. Soo Kim, Logan Loopkey

**Major Items Discussed:**

Soo and I have continously been in contact with one another discussing the project and giving updates. I also send her updates every Tuesday discussing where we are at, when and where we plan to be for the next sprint, and how this looks for the scope of our overall project. We also discuss any questions or concerns we have and ensure that one another is always in the loop and that all concerns are addressed.

# Feedback from Osgood

### Concerns from Osgood to Address

This document contains the concerns furnished by Professor Osgood.

[Osgood_Feedback_ID1.pdf](https://github.com/user-attachments/files/25429703/Osgood_Feedback_ID1.pdf)

### Addressed Concerns

This document contains short explainers that briefly state how/where/why/what (we) adress(es) the concerns, one by one.

[Addressed_Osgood_Concerns.pdf](https://github.com/user-attachments/files/25564053/Addressed_Osgood_Concerns.pdf)

# Requirements

## Overall Project Requirements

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
| MFR-003 | The game must deliver Educational Content (needs tweaking)         |
| NFR-004 | Game load within 5 seconds – no noticeable loadings                |
| NFR-005 | Less than 5 second animation in between scene transitions          |
| NFR-006 | There must be accessibility for motion sickness                    |
| NFR-007 | Minigame duration must not take longer than 5 mins                 |
| NFR-008 | Minigame resets after player exits scene                           |
| NFR-009 | Minigame should be continuous when steps away from it temporarily  |
| NFR-010 | UI displays must be readable within 1m distance                    |

# Inspection and Peer Reviews

Attached is the template, and inspection reports and peer reviews.

[Peer_Review_Inspection_Form.pdf](https://github.com/user-attachments/files/25565412/Peer_Review_Inspection_Form.pdf)

# Test Docs
[VR_Brain_Game_Test_Matrix.pdf](https://github.com/user-attachments/files/25566985/VR_Brain_Game_Test_Matrix.pdf)
[TestCase_Documentation.pdf](https://github.com/user-attachments/files/25566724/TestCase_Documentation.pdf)
[VRGame_TestCase_Documentation.pdf](https://github.com/user-attachments/files/25566984/VRGame_TestCase_Documentation.pdf)

# CI/CD Pipeline

### Work Done

- Set up GitHub Actions CI/CD workflows for automated testing
- Implemented Unity test automation using `game-ci/unity-test-runner`
- Created a reusable `unity-setup` composite action for checkout and caching
- Implemented Unity Library caching to reduce pipeline execution time
- Secured Unity authentication using GitHub Secrets

### Work In Progress

- Expanding Unity test coverage (Edit Mode and Play Mode)
- Automate the building process for WebGL
- Implement automated Unity WebGL builds using `game-ci/unity-builder`
- Improving pipeline performance through caching
- Add Android as a build target for Meta Quest 3S compatibility

### Work Planned

- Add automatic deployment of WebGL builds
- Implement test coverage reporting
- Expand multi-platform builds (Windows, mac, etc.)
- Add static code analysis and linting

# Risk Management

### Top 10 Risk Document

This document contains the current and former Top 10 risks. It also has our mitigation strategies and contingency plans for each risk laid out clearly.

[Risk Document.pdf](https://github.com/user-attachments/files/25566962/Risk.Document.pdf)


Below are the slides I made for the presentation, because they include the risk severity analysis and further show the changes in severity / likelihood (as some risks got more severe and others lessened). At first glance it looks like we are now in a much riskier state than initially, but that is just because we are being realistic as opposed to optimitic about the dangers we face.

![Slide15](https://github.com/user-attachments/assets/75333dc9-ba69-42af-9b07-884a250526a4)
![Slide16](https://github.com/user-attachments/assets/ca64458f-b0dd-465c-b68c-1444bc57f681)
![Slide17](https://github.com/user-attachments/assets/7d5c158c-dd07-4d5e-acf7-8faf6eb14c64)
![Slide18](https://github.com/user-attachments/assets/a9736726-f8c2-420d-a958-e24797314a15)
![Slide19](https://github.com/user-attachments/assets/8b094674-73f2-422a-8b02-056ecd0cad2d)
![Slide20](https://github.com/user-attachments/assets/b5f9f38d-3863-419a-a5c5-6d2de348637a)

As a fun note, most risks identified came to fruition, but most did not bite us in the butt because of our mitigation measures.

Another note, you may find that the hours entered in the time log were perhaps smaller than expected. Through the huge number of hours I spent reviewing PRs, I got to see a lot of the state of the system, watch our development processes, and talk to team members. So lots of the risk elicitation came through that inspection work.

# Requirements Change Control Process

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

The team used Planning Poker to estimate the complexity of issues and break down tasks that were too large or unclear. This helped ensure no issue was overly complex and reduced the risk of future setbacks. Since most of the group was unfamiliar with the type of project, this process was especially valuable in refining our initial scope and clarifying expectations.

We met in person for over an hour and a half to complete the session, discussing each issue in detail. After voting, we addressed any outlier votes, allowed team members to explain their reasoning, and then revoted. The final estimates reflect this renegotiation process. We broke down all tasks until they were no larger than approximately a 5 on the Fibonacci scale, which we used for scoring.

Our session was derailed when the online Planning Poker tool that was in the syllabus hit a paywall, causing us to lose some earlier data. However, we continued the process, and then ran in to the same issue. We then reconstructed our decisions through discussion and finalized the refined tasks on our GitHub Kanban board. Overall, the session was highly productive and will be repeated throughout the project. We have decided to attempt using [Free Planning Poker | Quick & Easy Estimates](https://free-planning-poker.com/) and if that does not work out, we will try another alternative in person such as using cards.

# Group Logs

### Meeting Log

[Meeting_Log_ID2.pdf](https://github.com/user-attachments/files/25537563/Meeting_Log_ID2.pdf)

### Activity Log

[Activity_Log.pdf](https://github.com/user-attachments/files/25566973/Activity_Log.pdf)\
[Whole_Project_Activity_Log.pdf](https://github.com/user-attachments/files/25566976/Whole_Project_Activity_Log.pdf)

### AI Use Log

12:03 a.m. addition sorry

[AI_Log.pdf](https://github.com/user-attachments/files/25567084/AI_Log.pdf)

# Team Knowledge Sharing

The team made a better effort in documenting findings and sharing knowledge. We did a couple team meetings in which the only objective was a team learning activity, and did some learning activities during regular meetings when the time was right. The team has continued to use the Discord chat for more immediate concerns that are easy to address in such format. We also continue to take advantage of sharing important links in our #important-links text channel and continuously helping one another out when one has a concern. We have made some documentation for consistent concerns, and as well the documentation to our knowledge sharing meetings
below.

[Team_Knowledge_Sharing.pdf](https://github.com/user-attachments/files/25537322/Team_Knowledge_Sharing.pdf)

[Dev-Team-‐-Writing-and-Unit-Testing-an-MVC-Feature.html](https://github.com/user-attachments/files/25561179/Dev-Team-.-Writing-and-Unit-Testing-an-MVC-Feature.html)

[Dev_Team_Handoff.pdf](https://github.com/user-attachments/files/25561977/Dev_Team_Handoff.pdf)

[Test_Team_Handoff.pdf](https://github.com/user-attachments/files/25561978/Test_Team_Handoff.pdf)

### How To Review A Pull Request Team Procedures

- make sure the Pull Request has the appropriate ID tag
- make sure that there are no merge conflicts, if there are the writer should merge the ID branch (ex. "Development") into their branch
- look at the "Files changed" tab and review all code files. There will be automatically generated files like ".meta" that can be looked at briefly but - can be assumed to be correct if the code is correct. So focus on .cs files, .jsons that are human written, and check that folder structure is being respected
- comment on the files which will start a "review"
- make sure that informal/formal specifications of methods (pre-conditions, post-conditions + return values) and classes (invariants, history properties, algebraic properties)
- make sure that comments are sufficient and code is readable (obscure parts can be refactored or commented)
- make sure that there are no loose ends (stubs that are forgotten, TODOs)
- make sure that any visual components are functional (test locally / request video + photo)
- make sure that test coverage is sensible (at least 3 per feature)
- make sure that multi-level logging is being used (Debug.Log / Debug.Warning / Debug.Error)
- make sure that semantic versioning && changelog is updated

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

```cs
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

- As you can see, `doorId` uses the `SerializeField` attribute. For the most part, instance variable attributes relating to game objects will not be set within C# code, instead being set in Unity's Inspector window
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

Define a separate variable from the private one, giving it getter and setter properties that act on the private variable. In the setter, the input is always defined as `value`. You should do error checking within any setter you write to make sure the input value is valid.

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

There is also an example of multi-level logging here. If the target door's key doesn't exist in the lookup table, `Debug.LogError()` is called with an error message
Unity has three types of logging functions

- `Debug.Log()`
- `Debug.LogWarning()`
- `Debug.LogError()`

There is also an assertion which is triggered if the `doorId` doesn't exist. Put assertions like this anywhere you expect some property to hold.

```cs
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

```cs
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

`XRGrabInteractable` will be used for anything that needs to be held, read into online documentation. By default, the player is able to adjust the held distance of an object via analog sticks, pressing forward to push the object and pressing backward to pull the object.

For controller input regarding object scripts (ex: pulling the trigger on a held gun), use the generated C# class `XRIInputActions`. Its parent `inputaction` file (representing bindings to actions) can be found in the samples package (I can’t remember what the exact path is right now). For subscribing to `inputaction` events, you could write something like:

```c#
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
```

Movement for the player is handled in two ways: traditional analog movement via the left analog stick, and instant teleportation (blink) handled by pressing up on the right stick, aiming where you’d like to go, then releasing. Players are also able to make smooth, coarse turns by tilting the right stick left and right.

In previous XR sample packages, pressing the A button (or equivalent) on the right controller makes the player jump. If this functionality is reimplemented in the future, please note that players can jump off of objects they are holding because they have rigid body components attached to them. This apparently can be fixed via collision layers.

# Bug Report Outline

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

# ID3 Plans

[ID3 Plan Table.pdf](https://github.com/user-attachments/files/25537974/ID3.Plan.Table.pdf)

[Logic Path MVP Outline.pdf](https://github.com/user-attachments/files/25566755/Logic.Path.MVP.Outline.pdf)

<img width="558" height="386" alt="Screenshot 2026-02-24 134806" src="https://github.com/user-attachments/assets/93211d57-67fc-45b8-908c-b1673255a36f" />

<img width="558" height="386" alt="Screenshot 2026-02-24 134424" src="https://github.com/user-attachments/assets/e5da60e0-77e8-4bbe-83c9-3be3ec7cf171" />

<img width="558" height="386" alt="Screenshot 2026-02-25 002614" src="https://github.com/user-attachments/assets/d4c50dbd-fcd7-4ddd-a495-c30d87471766" />

### ID3 Accountable Positions and Responsibilities

### Development Team

- Charles Gamboa (kgv201)

  - Derek Wassill (ygi418)
  - Connor Hamelin (crh082)
  - Joseph Obeng (yui253)
  - Purity Ochang (axb736)
  - Reynan Jr. Castro (rnc947)

### Test Team

- John Thoms (gvr812)​

  - Anish Bhagat (cyn482)​
  - Antoinette Rubia (mar092)​
  - Leif Benson (xpr548)​
  - Logan Fossenier (hzv143)​

#### Project Manager

- Logan Loopkey (lol699)

#### Build Master

- Purity Ochang (axb736)

#### Risk Manager

- Logan Fossenier (hzv143)

### ID3 Pair Programming Pairs

- Charles(Lead) <-> John(Lead)
- Derek <-> Anish
- Purity <-> Antoinette
- Joseph <-> Logan F
- Reynan Jr. / Connor <-> Leif

### ID3 Meeting and Pair Programming Times

**Pair Programming Times​**

- February 26th, 4:00pm-5:00pm​

- March 3rd, 5:00pm-630pm​

- March 5th, 4:00pm-5:00pm​

**Team Meetings:** ​

- February 26th 5:00pm-6:30pm​

- March 3rd 4:00pm-5:00pm (lab time)​

- March 5th 5:00pm-6:30pm

### ID3 Deadlines

- Feature Freeze: March 5th @ 6pm to ensure enough time for reviews and merge conflicts
- ID3 Deadline: March 8th @ 1159pm

**Organize and perform a bug party for social testing**

## ID3 Mini Milestones

|        |                                                                                                                                                                                                            |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MM-001 | Planning poker with group at first meeting of ID3 to go through requirements and issues to negotiate complexity and restructure any issues needed                                                          |
| MM-002 | Resolve merge conflict PR #50 script templates. Logan F, Charles, and Leif will resolve and merge into development then main                                                                               |
| MM-003 | Resolve other PR’s that did not make the feature freeze and are ready waiting to go for Wednesday's deadline for ID2 to pass                                                                               |
| MM-004 | Reorganize folders involving editmode, playmode, and controllers folder to ensure navigation ease and overall project cleanliness to avoid blunders                                                        |
| MM-005 | Clean up asmdefs files for each test file to make sure they all in one testfile                                                                                                                            |
| MM-006 | Complete 3 peer reviews in the first week of ID3 to ensure members are on the right track and having their work reviewed                                                                                   |
| MM-007 | Walk through role responsibilities with shadows to ensure all shadows are prepared in the case of an emergency or any role changes                                                                         |
| MM-008 | Delete all branches from previous ID to ensure a clean slate and that all members are starting from the right point                                                                                        |
| MM-009 | Clean up Issue board and start fresh for ID3. Move any necessary issues that did not make it on ID2 to ID3 milestone and close any duplicates                                                              |
| MM-010 | Walk through ID2 hand-in as a group to see missed artifacts and hold members accountable for those who have not been participating. Then use this to plan ID3 and what the team needs to do moving forward |
