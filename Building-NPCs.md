# NPC Build Guide for QW

I have set up an infrastructure where you can easily add an NPC into our world that walks around, greets the player, and has branching dialogue. This page has information on how to add one of these to the world. 

## Creating a new Character
1. Make a child class of BP_NPC_Base.

The first step to creating a new NPC is to make a new child of BP_NPC_Base. Go to the ```Content/QianlongsWorld/NPCs/Characters``` folder and click "Add" in the Content Drawer. Choose "Blueprint class" and then search BP_NPC_Base. Name it whatever you like. Include the prefix BP_ to indicate that it is a blueprint. You can also copy the BP_NPC_Base file from the ```NPCs/Core``` folder instead.

2. Changing appearance.

To change the way the NPC looks you want to edit the Mesh with the skeleton icon next to it. You can replace this with your own mesh from something like MetaHuman or you can just play with the default one. 

   - Making the mesh smaller: Using the "Scale" parameter in in the Transform section of the details panel

   - Change mesh color: Create a material instance of the materials already there so way you don't change every object that uses the material already on the model. In your character click the folder icon under the material. This opens up the content browser to the material. Right click the material in the browser and click "Create Material Instance." Move the material instance to the ```NPCs/Characters/Materials``` folder and name it something like MI_MyNPCsMaterial. Open material editor by double click and play round with it. Changing the "paint tint" in the material will let you add color to the default models.

   - Adding child static mesh. You can also add things to the mesh, like a hat or something they hold. Click the "mesh" in the Components tab and click the add button. search for static mesh and add whatever you like. Click on the new static mesh and rename it. Then in the new mesh's details panel you can attach it to a part of the parent skeleton with "sockets." Go to the "Parent Socket" under "Sockets" (or search for it). You can click to go through all of the available sockets. For hats and the like use the "head" socket. For held things use "hand_r" or "hand_l". Then move the mesh into position (by default it may be in the characters body or floating in space) using the normal move, rotate, scale widgets.

## Character profiles
NPC behavior is set using profiles. These are data assets that contain a template for variables the NPC AI uses for things like movement speed.  

Character profiles live in ```NPCs/Profiles```. To create a new profile either duplicate an already present profile or create one from scratch. If you duplicate a profile be sure to SHUT ALL OTHER PROFILES except the new one. It is very easy to accidentally edit the wrong profile.

1. Create new profile by clicking "Add" in the ```NPCs/Profiles``` and search for "Data Asset" and add it. THen search for "PDA_NPCProfile" in the next window. Name it something like DA_MyNewProfile. Double click it to open.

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
| Dialogue | Start Row | This is the row in the data table that starts the conversation |




## Dialogue
The highest payoff in working with NPCs is in building complex conversations. Dialogue that you want to be shared across levels should be saved in ```NPCs/Dialogues```. Dialogue that only lives in your level should live in your level folder.

### Dialogues live in a Data Table
```NPCs/Templates``` contain a file called DT_Dialogue_Template. Copy and paste this to wherever you want to save your dialogue. Alternatively, create a new data table with the "add" menu selecting "Data Table" as the type of object. When prompted set S_DialogueLine as the structure.

The "Start" row is already present in the template. Just fill out what you want the NPC to say to the player in the "Line" box. 

To add more to the conversation press the + Add button at the top. Then double click "NewRow" (or "NewRow_0" etc) to rename the row. Give it a short sensible name that describes the contents of the row.

If you want the player to be able to respond to the NPC in various ways, use "Choices." Click the + next to choices and put the text you want displayed in ChoiceText. In NextRow you should put the name of the row you want the conversation to jump to if the player clicks that button. This the value you used to replace "NewRow"

#### Memory
NPCs can remember conversations already had or other kinds events. These are controlled using game tags. These tags can either be set manually in the unreal editor or loaded from a data table. The easiest way to do this is in the NPCs/Facts/Data data table called DT_NPCFactTags. If you want to add something for an NPC to remember in this table double click NewRow and rename it something clear. In the bottom "Gameplay Tag" section add a tag in the Tag box. It should be formated like this
Fact.NPCName.FactToRemember
This will create tags you can add to the conversation.
Add a dev comment to describe what event this is remembering.

#### Adding facts to the conversation
Going back to your dialogue table you can now reference the tags you created to influence the conversation.
In the "Choices" section you can elect to show or hide the choice based on tags being set. You can also set a tag (SetsFacts) upon the player making a certain choice.

You can set facts from the base dialogue (SetsFacts below Choices). Then you can say if certain tags are set ThenGoTo a different row. This is particularly useful for having one line of dialogue on first meeting and a different line on further interaction.


### Profiles 
These are Data Assets that control the general characteristics of different types of NPCs. They allow you to flexibly set things like names, behavior logic profiles, speed, dialogue, and so forth. These are found in the NPCs/Profiles folder. 

If you want to create a new type of NPC a profile lets you customize them.

### State Trees
These contain the actual logic of a particular NPC. If you want new types of behaviors you may need to create these yourself.

#### State Tree Tasks
StateTreeTaskBlueprintBase that defines a specific action (face the player, get next point on route, say something, etc).
