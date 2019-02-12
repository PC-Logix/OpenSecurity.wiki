# Rolldoor Controller

![](https://i.imgur.com/Yz8te4J.png)

Recipe:
* 3x Nether Quartz
* 2x Microchip Tier2
* 2x Transistor
* 1x Control Unit (CU)
* 1x Cable

is used to controll [Rolldoor](Rolldoor)

### notes
rolldoor controller can be camouflaged by rightclicking it with a valid solid block

color of the rolldoor can be changed by rightclicking the controller with dye

## Methods

```lua
getHeight():integer -- returns the height/end position of the door
getPosition():double -- returns the current position of the door
close():boolean -- moves the door to end position
open():boolean -- moves the door to position 0
toggle():boolean -- toggles the door (closes if its at position 0, opens otherwise)
isMoving():boolean -- guess it
setPosition(double:targetPosition):double -- moves the door to the provided position [range: 0 - height]
setSpeed(double:moveSpeed):double -- sets the move speed of the rolldoor, returns the new speed value [range: 0.1 - 3]
```

