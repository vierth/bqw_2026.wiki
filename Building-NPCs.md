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

#### Dialogues live in a Data Table
NPCs/Templates contain a file called DT_Dialogue_Template. Copy and paste this to wherever you want to save your dialogue. Alternatively, create a new data table with S_DialogueLine set as the structure.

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
