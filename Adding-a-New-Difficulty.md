*On this Example, i will be adding a new difficulty called "Crazy", all charts for this difficulty should end with "-crazy".*

***For adding a new Difficulty in Source you should either:***

# Method 1 (Both Lua and Source code)
## Open the Master Editor Menu

Press 7 on the Main Menu and select the Week Editor.

![image](https://user-images.githubusercontent.com/30373294/194784825-2e401794-ad9f-4152-a442-0f0e74f03666.png)

Go to the "Other" tab and write your difficulties names under "Difficulties".

![image](https://user-images.githubusercontent.com/30373294/194784840-d8261d59-940a-4046-b934-4d20da3ad812.png)

Save your week and you should be almost ready to go! Skip Method 2 of this tutorial page and go to "Files needed".

# Method 2 (Source code-only)
## Adding to the list

This is probably the easiest part. Our difficulty will be called `Crazy`, and the chart suffix will be `-crazy`

Open CoolUtil.hx inside `source/`, right at the start, you will see this array:

![image](https://user-images.githubusercontent.com/30373294/194784852-492683ae-4692-4292-a932-b032d3139f59.png)

So... add your new difficulty to it, like this.

![image](https://user-images.githubusercontent.com/30373294/194784854-fd2ca084-6e40-4b16-87dd-c4bd19aff898.png)

# Files needed

You will need the difficulty image for the Story mode menu, and you're also gonna have to do the Crazy difficulty chart to all songs. Here's my Crazy difficulty image for an example:

![image](https://user-images.githubusercontent.com/30373294/194784858-42e830ee-a2f7-4744-97a3-d0402d31a918.png)

Put this image inside `assets/preload/images/menudifficulties/` with it being named `crazy.png` and we're ready to go! If you've done everything alright, it should be in and working properly!
![image](https://user-images.githubusercontent.com/30373294/194784866-0ecba3b0-c56e-498d-843c-70c14cd86e4d.png)
![image](https://user-images.githubusercontent.com/30373294/194784870-905c22cb-6769-42aa-aab6-c2fb3306d607.png)


