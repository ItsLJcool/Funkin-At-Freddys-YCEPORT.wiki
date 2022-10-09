# Characters/Portraits
## Files needed

The Character portrait .png AND .xml files.

![image](https://user-images.githubusercontent.com/30373294/194785113-6b2d589f-07ee-461d-be59-384fde61742c.png)

## Doing the Portrait

Go into the Main Menu and Press 7 to Open the Editors Master Menu.

(This is the Main Menu, just in case you don't know what that means.)

![image](https://user-images.githubusercontent.com/30373294/194785115-8799075b-430f-4ed0-8976-e989fa66746d.png)

Then select "Dialogue Portrait Editor".

Once you're in, this is what you should be seeing:

![image](https://user-images.githubusercontent.com/30373294/194785121-e2564a88-231d-4655-b119-ce86f7e384da.png)

Fill the fields and add the animations you want.

After that, save your new Dialogue Portrait JSON file on `mods/images/dialogues/`

You now should be ready to do your Dialogue.
# Dialogues

Open the Editors Master Menu and select "Dialogue Editor".

![image](https://user-images.githubusercontent.com/30373294/194785164-2056f5f5-a24a-4472-bd72-2004ae00590c.png)

Just read the texts at the upper part of the screen, which explains how to use the Editor.

Fill the fields as you wish, then save the dialogue.json file it generates in the same folder as your Song's charts.
# Playing your Dialogue (on LUA/Downloaded Build)

[Click here to download this script (drop it in your Song's charts folder).](https://cdn.discordapp.com/attachments/866856727621795850/890335034786062336/script.lua)
# Playing your Dialogue (on Source Code)

Go into source/PlayState.hx and search for this line:

![image](https://user-images.githubusercontent.com/30373294/194785174-f96bdacf-7836-42b1-9e6d-d9f2ec621868.png)

Now change it to this (Obviously replacing the "your-song-name" to... Your song's name):

![image](https://user-images.githubusercontent.com/30373294/194785178-4e67a2e4-3ad3-49cc-be6c-7d62b07e7dde.png)

Compile your build and you should be ready to go!