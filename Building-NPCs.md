# NPC Build Guide for QW

I have set up an infrastructure where you can easily add an NPC into our world that walks around, greets the player, and has branching dialogue. This page has information on how to add one of these to the world. 

## Creating a new Character
1. Make a child class of BP_NPC_Base.

The first step to creating a new NPC is to make a new child of BP_NPC_Base. Go to the ```Content/QianlongsWorld/NPCs/Characters``` folder and click "Add" in the Content Drawer. Choose "Blueprint class" and then search BP_NPC_Base. Name it whatever you like (BP_MyPoet, for example). Include the prefix BP_ to indicate that it is a blueprint.

2. Changing appearance.

To change the way the NPC looks you want to edit the Mesh with the skeleton icon next to it. You can replace this with your own mesh from something like MetaHuman or you can just play with the default one. 

   - Making the mesh smaller: Using the "Scale" parameter in in the Transform section of the details panel

   - Change mesh color: Create a material instance of the materials already there so way you don't change every object that uses the material already on the model. In your character click the folder icon under the material. This opens up the content browser to the material. Right click the material in the browser and click "Create Material Instance." Move the material instance to the ```NPCs/Characters/Materials``` folder and name it something like MI_MyNPCsMaterial. Open material editor by double click and play round with it. Changing the "paint tint" in the material will let you add color to the default models.

   - Adding child static mesh. You can also add things to the mesh, like a hat or something they hold. Click the "mesh" in the Components tab and click the add button. search for static mesh and add whatever you like. Click on the new static mesh and rename it. Then in the new mesh's details panel you can attach it to a part of the parent skeleton with "sockets." Go to the "Parent Socket" under "Sockets" (or search for it). You can click to go through all of the available sockets. For hats and the like use the "head" socket. For held things use "hand_r" or "hand_l". Then move the mesh into position (by default it may be in the characters body or floating in space) using the normal move, rotate, scale widgets. Be sure to set the mesh's collision to "no collision" otherwise it will block things.

3. Add a default profile
In your NPCs' Blueprint (BP_MyPoet, for example) you can set a default profile by clicking on "Class Defaults" in the toolbar along the top of the editor window. From there you can pick a profile. Come back and add this once you've created a profile (or add one of the already made profiles).

## Character profiles
NPC behavior is set using profiles. These are data assets that contain a template for variables the NPC AI uses for things like movement speed.  

Character profiles live in ```NPCs/Profiles```. To create a new profile either duplicate an already present profile or create one from scratch. If you duplicate a profile be sure to SHUT ALL OTHER PROFILES except the new one before you start editing. It is very easy to accidentally edit the wrong profile.

1. Create new profile by clicking "Add" in the ```NPCs/Profiles``` and search for "Data Asset" and add it. Then search for "PDA_NPCProfile" in the next window. Name it something like DA_MyNewProfile. Double click it to open.

2. Build the NPC profile

| Section | Variable | Description |
| --- | --- | --- |
| General | Default Name | This sets the name of the NPC. This can be overridden when you add it to the level by changing the NPC name inside the level editor. |
| AI | Behavior | This is a state tree that defines the logic of the profile. This is where the actual AI of the NPC lives. This guide does not cover how to create new State Trees, but if you need a new one I can show you how to build one |
| Movement | Walk Speed | How fast the character moves between points |
| Movement | Wander Radius| This defines how far a Wanderer NPC can move before it stops |
| Movement | Pause Time | How long the NPC makes a stop for (there is some variability built in) |
| Movement | Spot Tag | This is used to associate an NPC with "Spots" which are waypoints profiles use |
| Dialogue | Dialogue | The data table that holds an NPC's dialogue |
| Dialogue | Start Row | The row in the data table that starts the conversation |
| Dialogue | Greet Line | A line of text that hovers above the NPCs head |
| Dialogue | Greet Distance | How far away the text above the head is visible |
| Dialogue | Name Distance | How far away the NPC name is visible |

Not all NPCs use all of the info, but we will add more as logic expands.


## Dialogue
The highest payoff in working with NPCs is in building complex conversations. Dialogue that you want to be shared across levels should be saved in ```NPCs/Dialogues```. Dialogue that only lives in your level should live in your level folder. [A claude generated "make a conversation" guide lives here](Write-a-conversation)

### Dialogues live in a Data Table

```NPCs/Templates``` contain a file called DT_Dialogue_Template. Copy and paste this to wherever you want to save your dialogue. Alternatively, create a new data table with the "add" menu selecting "Data Table" as the type of object. When prompted set S_DialogueLine as the structure.

The "Start" row is already present in the template. To add more to the conversation press the + Add button at the top. Then double click "NewRow" (or "NewRow_0" etc) to rename the row. Give it a short sensible name that describes the contents of the row.

#### Adding a Dialogue to an NPC.
You can set a dialogue for an NPC by adding it to the NPC Profile described above. If you do not do this, the NPCs using this profile will not have a stored dialogue when you add it to a level.

#### Dialogue Row editor
| Variable | Description |
| --- | --- |
| Line | The text that appears in the dialogue box |
| Choices | The responses available to the player (more info below) |
| SetFacts | Tags that get set when the dialogue text appears. Clicking into the box brings up all available gameplay tags. You can click a tag to set it. |
| IfFacts | If Facts | If a tag here is set, then the NPC switches to a different line |
| ThenGoTo | The Row Name of the line to switch to if IfFacts is true |

##### Choices
You can set as many possible responses to the NPC dialogue as you like. If you leave this blank, the template defaults to "Goodbye" and pressing it exits the conversation. To add a choice press the circled +. 

| Variable | Description |
| --- | --- |
| ChoiceText | The response text. Appears in a button so player can click on it |
| NextRow | The row in the dialogue data table that should appear when a player clicks this choice. This is the name that you set when you changed the row name by double clicking it |
| ShowIf | Only show the line if specific tags are already set |
| HideIf | Hide the line if specific tags are already set |
| SetFacts | Tags that get set when the player clicks this choice |

##### "Fact"
The tags that get set and checked in the SetFacts, IfFacts, ShowIf, and HideIf fields are gameplay tags. These allow you to modify the dialogue based on player behavior/history. You will need to create them before you can set them in your conversation. These tags can either be set manually in the unreal editor or loaded from a data table. 

```NPCs/Facts/Data``` contains a data table called DT_NPCFactTags. You can add tags as rows in this table. When you add a row double click "NewRow" and give it a sensible name. 

**Row Editor**
| Variable | Description | Format |
| ---| --- | --- |
| Tag | The "Fact" Tag used to "remember" something| Fact.NPCName.Event (This creates a structure where Fact contains NPCName contains Event)|
| Dev Comment | A description of what the tag is going to be used for, shows on hover | A string |

### State Trees
These contain the actual logic of a particular NPC. If you want new types of behaviors you may need to create these yourself.

#### State Tree Tasks
StateTreeTaskBlueprintBase that defines a specific action (face the player, get next point on route, say something, etc).

## Adding NPC to Level with Navigation
In order for you NPC to navigate a level that you create you will need to add a Navigation Mesh to the level. You do this by searching for "Nav Mesh Bounds Volume" in the place actors tab and dragging it into your level. Scale it up so it covers where you want your NPC to be able to go. After you place it and scale it up, if you click into the viewport and press the P button it should show a green field where the NPCs can go.

### Adding NPC into the level
[A claude generated guide for this with more up to date instructions lives here](Placing-NPCs)
Drag the NPC you created into the level. It should snap to the floor. I suggest adding a custom name to the NPC in the Outliner. Once your NPC exists in the level you can adjusts its behavior in the "Details" panel under "NPC". 

### Adding a profile
Add the DA_Profile you created for the NPC in the details tab (unless you already set it as the class default.

### Spots and Routes
Some profiles are designed to go to spots on the map or follow routes. 

#### Spots
You can add spots (```NPCs/Core/BP_NPCSpot```) by dragging the blueprint into the level. Give it a name you can remember. They can be easy to get confused when you add many to a level. I suggest creating a folder where you can put both the NPC and its associated spots.

Move the spot to where you want it in the world. The arrow pointing forward indicates what direction the NPC will face when they get there. Rotate along the Z axis to get it to point in the direction you want.

You associate a spot with an NPC by clicking on the NPC, scrolling to "HomeSpot" in details (under NPC/Movement) and clicking the eye dropper. Then find the spot in the level and click on it. This associates the two.

#### Routes
You can add routes (```NPCs/Core/BP_NPCRoute```) via the same process. Except the route is a spline. You can click on the white end boxes to extend the spline. Right clicking the spline between two spots will let you add another anchor. You can add as many as you like. Use the movement widget to move the spots throughout the level. As long as they are in the nav mesh, an NPC will move from anchor to anchor. Associate the two using the same approach as with a spot.