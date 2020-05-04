Making a quest is fairly simple, it revolves around ~creating a file in your saves directory~ called "quests.qw" every save will load from this file [as of 1.0.2 you place your quests.qw and your setup.qw files in config/QuestWeaver/ !]

[**There is now a GUI based Questline builder, click here!**](http://jsjbdev.github.io/mc/mods/QuestlineBuilder) Some things will still need to be done manually at the present moment, so read on as well!

An Example file would look like this:
```
#name, description, condition, arguments, icon location, hovertext, xLoc, yLoc, requirements, category
first_quest;;this is a test quest;;has;;minecraft:diamond,1;;minecraft:textures/item/diamond.png;;test;;0;;0;;nil;;intro
second quest;;this is another quest, ive actually bothered to test out the string wrap this time §dthis bit is purple, which is nice;;has;;minecraft:stone,1;;minecraft:textures/item/emerald.png;;test;;2;;2;;first_quest;;main
!questweaver:textures/gui/arrows/vertical.png;;0;;1;;first_quest;;intro
!questweaver:textures/gui/arrows/right-up.png;;0;;2;;first_quest;;main
!questweaver:textures/gui/arrows/horizontal.png;;1;;2;;first_quest;;intro
```
In game, after completing first_quest, the screens look like this (_yes this is a mockup_):

![page1intro](https://i.ibb.co/3fW619z/Screenshot-2.jpg)

![page2main](https://i.ibb.co/qsH89t5/Screenshot-1.jpg)

there are 3 different types of line in this file:
* Comments (denoted by a #)
* Connectors (denoted by a !)
* Quests (denoted by having no special character at the start)

## Comments
Random strings of text used to make it easier for a maintainer or developer to under stand whats going on, the comment in this file tells you the layout of a quest

## Connectors
Connectors are icons that load onto the quest grid but are there for aesthetic reasons. You can find a list of icons [prebuilt into QuestWeaver here](https://github.com/JSJBDEV/QuestWeaver/wiki/prebuilt-icons)

A connector is set up by starting the line with a "!" followed without spaces by a texture file reference, then each component of the connector is separated by a ;; 
it is arranged:
`!icon;;x position;;y position;;required completed quest;;quest category`
as seen above

___icon:___ an identifier reference to a texture location, for example, a diamond would be `minecraft:textures/item/diamond.png`

___x and y position:___ numbers referencing the location of this connector from the top left of the screen, this locations are not exact coordinates, 0;;0 would put it in the first slot and 1;;0 would put it in the next slot horizontally

___required completed quest:___ the name of a quest that is required to be completed before this connector shows up, if you want no requirements this should be "nil"

___quest category:___ the page/category this quest is in, the first page shown on opening the book is always "intro"

## Quests
> The actual thing you came here for.
A quest consists of an Icon on the quest grid that when clicked will:
1. check to see if the quest conditions have been met
2. display the quest description/text

A quest, as seen in the comment on the first line is arranged:
`name;;description;;condition;;arguments;;icon;;hovertext;;xLoc;;yLoc;;requirements;;category`

___name:___ the name of this quest, it must be unique, don't use spaces, use underscores "_" they will be displayed as spaces

___description:___ a description for this quest, this should include what you actually have to do to complete this quest, in here you can use "§" colour codes to spice up you text, the text wrapping function may remove this formatting if its over multiple lines, so you can just write it again. [go here for a formatting code reference](https://minecraft.gamepedia.com/Formatting_codes)

___condition:___ the condition value to check for if this quest is complete, by default there are 4:
* **has**: check if the player has an amount of an item (args: "item,amount")
* **take**: same as has, but removes the item from the players inventory (args: "item,amount")
* **score**: checks to see if a player has a certain scoreboard score, useful for kill counts and other statistics (args:"scorename,scoreamount")
* **tag**: checks if the player has a certain scoreboard tag (args: "tag")

___arguments:___ the data to do with the condition as seen in the conditions above, if there are 2 data parts you  use a comma "," with no spaces to separate it so `has;;minecraft:diamond,1` uses the "has" condition and checks whether the player has 1 diamond in there inventory

___icon:___ an identifier reference to a texture location, for example, a diamond would be `minecraft:textures/item/diamond.png`

___hovertext:___ that text that shows up when you hover over the quest icon

___x and y position:___ numbers referencing the location of this quest from the top left of the screen, this locations are not exact coordinates, 0;;0 would put it in the first slot and 1;;0 would put it in the next slot horizontally

___requirements:___ the name of a quest that is required to be completed before this quest shows up, if you want no requirements this should be "nil"

___quest category:___ the page/category this quest is in, the first page shown on opening the book is always "intro"

## Setup
so that you can generate you scoreboards and execute other commands on obtaining the quest book, you can also create a file in the save directory called **setup.qw** this file is simply a list of commands (with no /) that are executed the first time someone picks up a quest book, these can be any command that Minecraft considers valid and will be executed with operator permissions.


