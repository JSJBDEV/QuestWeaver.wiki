Making a quest is fairly simple, it revolves around creating a file in your saves directory called "quests.qw" every save will load from this file

An Example file would look like this:
```#name, description, condition, arguments, icon location, hovertext, xLoc, yLoc
first_quest;;this is a test quest;;has;;minecraft:diamond,1;;minecraft:textures/item/diamond.png;;test;;0;;0;;nil;;intro
second quest;;this is another quest, ive actually bothered to test out the string wrap this time §dthis bit is purple, which is nice;;has;;minecraft:stone,1;;minecraft:textures/item/emerald.png;;test;;2;;2;;first_quest;;main
!questweaver:textures/gui/arrows/vertical.png;;0;;1;;first_quest;;intro
!questweaver:textures/gui/arrows/right-up.png;;0;;2;;first_quest;;main
!questweaver:textures/gui/arrows/horizontal.png;;1;;2;;first_quest;;intro`

there are 3 different types of line in this file:
* Comments (denoted by a #)
* Connectors (denoted by a !)
* Quests (denoted by having no special character at the start)

