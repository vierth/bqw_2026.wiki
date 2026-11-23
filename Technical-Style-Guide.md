# Project Structure

In order to keep this project well structured as you add your components, please follow the following structure:

```text
Content/ # contains all the files for the game
├──QianlongsWorld # contains everything we make for the game
│   ├──Audio
│   │   ├──Classes
│   │   ├──Modulation
│   │   ├──Music
│   │   ├──SoundEffects
│   ├──Core
│   │   ├──Settings
│   ├──Data
│   ├──Features
│   │   ├──FastTravel
│   │   ├──Inventory
│   ├──HutongLayout
│   ├──Input
│   │   ├──Actions
│   │   ├──Touch
│   ├──Interactions
│   ├──Levels
│   │   ├──WorldMap
│   │   ├──...
│   ├──Meshes

│   ├──NPCs
│   │   ├──Characters
│   │   ├──Core
│   │   ├──Profiles
│   │   ├──StateTress
│   │   │   ├──Tasks
│   ├──PlaceLabels
│   ├──Player
│   │   ├──Blueprints
│   │   ├──Components
│   ├──Textures
│   ├──UI
│   │   ├──Fonts
│   │   ├──HUD
│   │   ├──MainMenu
│   │   ├──PauseMenu
├──Materials # for materials from other sources
├──Textures # for textures from other sources
```
## Organization approach
Related components should live together, while items that will be used across the project should live at the highest sensible level. So a data structure is only used for a pause menu should live in the pause menu, but a font used across UI elements should live in the UI folder (and not in the PauseMenu folder).