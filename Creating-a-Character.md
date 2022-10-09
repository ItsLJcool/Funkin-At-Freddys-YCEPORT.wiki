# Files Required

You're going to need your character's .png and .xml files, they must have the same file name.

Although that's optional, you will also need your character's health icon, it must be a **300x150** .PNG file!

Put the character .png/.xml files inside `mods/images/characters/` and put the health icon inside `mods/images/icons/`.
# Doing the deed

Press 8 during a song to open the Character Editor.

In this case i will be doing a character named `bf-bald` the character .png/.xml is called `BaldBF_Assets` and the health icon file is called `bf-bald.png`.

This is what you should be seeing when you open the Character Editor:

![image](https://user-images.githubusercontent.com/30373294/194784992-3b0ef631-4530-41af-93a6-1217b409c6cf.png)

First off of all, this is very important, you have to check/uncheck the box saying if your character is Playable or not, in my case i will be doing a playable character.

![image](https://user-images.githubusercontent.com/30373294/194785005-4e7cc495-f240-4bcd-9589-b1c7caf1c4d0.png)

Now just type the character image and health icon name and press the "Reload image" button:

![image](https://user-images.githubusercontent.com/30373294/194785011-cf85c511-86f7-49b5-bb9a-f7d26393885c.png)

Once loaded, you now have to adjust the character's position to whatever you prefer.

In my case, those were my settings:

![image](https://user-images.githubusercontent.com/30373294/194785015-424f3f39-f9fb-47da-8af0-84e17e780f6e.png)

Now, you just have to add the animations and configure the offsets:

![image](https://user-images.githubusercontent.com/30373294/194785018-e417177f-21c5-4839-9300-f9406ccc9398.png)

Once you're done with it, go to the Character tab and press the "Save Character" button.

Save your character file in `mods/characters/`
# Making the character show up on Chart Editor

Go to `assets/data/` and open characterList.txt

Type in your character name and save:

![image](https://user-images.githubusercontent.com/30373294/194785033-7f3eaffb-6406-4bcb-87f0-3aef3de8fb86.png)

Final Result

Open Chart Editor and set the Boyfriend/Opponent as your new character, if everything was done correctly it should be working just fine.

![image](https://user-images.githubusercontent.com/30373294/194785036-00b72a54-09a7-4773-b6fd-daa1f79f2faa.png)
