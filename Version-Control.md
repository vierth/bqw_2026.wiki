We will be using [Lore](https://lore.org/) for version control. It is experimental, so we may run into hicups, but overall it should be fine. Please install it on your computer. This is what will allow us to easily share a single project and keep things in sync.

# Lore installation
Follow the instructions on this website: [Quickstart](https://epicgames.github.io/lore/tutorials/quickstart/)

You will need to run the commands to set up lore either with the terminal (Macintosh/Linux) or with PowerShell (Windows)

Do not worry about setting up your own persistent server, we will be using a shared server available only on Princeton's network.

# Lore basic use
After you have installed the Lore CLI, then you can pull from the class repository to get the current status of the project.

lore clone lore://[ipadress]/qianlongsworld qianlongsworld-myname --use-shared-store

Create a .loreignore file and save it in the project's root folder. This should ignore .DS_Store, Binaries/, Build/, DerivedDataCache/, Intermediate/,Saved/, *.pdb, *.ilk

