# NPC Build Guide for QW

I have set up an infrastructure where you can easily add an NPC into our world that walks around, greets the player, and has branching dialogue. This page has information on how to add one of these to the world. 

## Creating a new Character
### Make a child class of BP_NPC_Base
The first step to creating a new NPC is to make a new child of BP_NPC_Base. Go to the Content/QianlongsWorld/NPCs/Characters folder and click "Add" in the Content Drawer. Choose "Blueprint class" and then search BP_NPC_Base. Name it whatever you like.

#### Changing appearance
To change the way the NPC looks you want to edit the Mesh with the skeleton icon next to it. You can replace this with your own mesh from something like MetaHuman or you can just play with the default one. I will make the mesh smaller and change the color. The easiest way to do this is to create a material instance of the materials already there (that way you don't change every object that uses the material).

You can also add things to the mesh, like a hat or something they hold. 

### Dialogue
The highest payoff in working with NPCs is in building complex conversations. Dialogue that you want to be shared across levels should be saved in NPCs/Dialogues. Dialogue that only lives in your level should live in your level folder.

#### Dialogues live in Data Table
NPCs/Templates contain a file called DT_Dialogue_Template. Copy and paste this to wherever you want to save your dialogue.

### Profiles 
These are Data Assets that control the general characteristics of different types of NPCs. They allow you to flexibly set things like names, behavior logic profiles, speed, dialogue, and so forth. These are found in the NPCs/Profiles folder. 

If you want to create a new type of NPC a profile lets you customize them.

### State Trees
These contain the actual logic of a particular NPC. If you want new types of behaviors you may need to create these yourself.

#### State Tree Tasks
StateTreeTaskBlueprintBase that defines a specific action (face the player, get next point on route, say something, etc).
