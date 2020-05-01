Making a quest is fairly simple, it revolves around creating a file in your saves directory called "quests.qw" every save will load from this file

An Example file would look like this:
```#name, description, condition, arguments, icon location, hovertext, xLoc, yLoc, requirements, category
first_quest;;this is a test quest;;has;;minecraft:diamond,1;;minecraft:textures/item/diamond.png;;test;;0;;0;;nil;;intro
second quest;;this is another quest, ive actually bothered to test out the string wrap this time §dthis bit is purple, which is nice;;has;;minecraft:stone,1;;minecraft:textures/item/emerald.png;;test;;2;;2;;first_quest;;main
!questweaver:textures/gui/arrows/vertical.png;;0;;1;;first_quest;;intro
!questweaver:textures/gui/arrows/right-up.png;;0;;2;;first_quest;;main
!questweaver:textures/gui/arrows/horizontal.png;;1;;2;;first_quest;;intro
```

there are 3 different types of line in this file:
* Comments (denoted by a #)
* Connectors (denoted by a !)
* Quests (denoted by having no special character at the start)

## Comments
Random strings of text used to make it easier for a maintainer or developer to under stand whats going on, the comment in this file tells you the layout of a quest

## Connectors
Connectors are icons that load onto the quest grid but are there for aesthetic reasons you can find a list of ones prebuilt into questweaver here

A connector is set up by starting the line with a "!" followed without spaces by a texture file reference then each component of the connector is separated by a ;; it is arranged
`!icon;;x position;;y position;;required completed quest;;quest category`
as seen above

___icon: an identifier reference to a texture location, for example, a diamond would be `minecraft:textures/item/diamond.png`___

___x and y position: numbers referencing the location of this connector from the top left of the screen, this locations are not exact coordinates, 0;;0 would put it in the first slot and 1;;0 would put it in the next slot horizontally___

___required completed quest: the name of a quest that is required to be completed before this connector shows up___

___quest category: the page/category this quest is in, the first page shown on opening the book is always "intro"___

## Quests
The actual thing you came here for.
A quest consists of an Icon on the quest grid that when clicked will:
1. check to see if the quest conditions have been met
2. display the quest description/text

A quest, as seen in the comment on the first line is arranged
`name;;description;;condition;;arguments;;icon;;location;;hovertext;;xLoc;;yLoc;;requirements;;category`




