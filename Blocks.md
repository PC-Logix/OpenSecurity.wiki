# Blocks
## OSAlarm
![](http://michi.pc-logix.com/2015-06-14_02-00-59.png)

Computer or Redstone controlled though right now there is no way to change the alarm sound outside of computer control.

### Methods:
    alarm = component.os_alarm

    alarm.setAlarm("klaxon2") Allows you to change the alarm played, 
    the default config is klaxon1 and klaxon2 and the default sound is klaxon1

    alarm.setRange(15-150) Sets the range in blocks from the alarm block, allowed range is 15 - 150
    alarm.activate() It.. activates the alarm.
    alarm.listSounds() returns a table of configured alarms.
    alarm.deactivate() It.. deactivates the alarm.

## RFID Reader Block

![](http://michi.pc-logix.com/2015-06-14_02-00-14.png)

RFID Reader Block you to read RFID Cards in a players inventory

### Methods
    rfid = component.os_rfidreader
    rfid.scan(optional int:1-64)
Scans for all entites for RFIDs within range default is 16 blocks, if you specify an integer it will scan that area, large areas can cause lag.
This will queue a signal with the name rfidData 4 parameters will be returned: uuid, playerName, distance, and data.
It will also return the data in a table.
The max range is configurable in the mod's config file, though the maximum is 64 blocks even there.

### Example Program:

    output = component.os_rfidReader.scan(10)
    for k, v in pairs(output[1]) do
      print(k, v)
    end
It would return:

    uuid    (uuid)
    data    (data)
    player  (player)
    range   (range)

## Card Writer

![](http://michi.pc-logix.com/2015-06-14_02-15-10.png)

Card Writer, writes RFID, MagCards and EEPROMs.
### Methods:
    writer = component.os_cardwriter
    writer.write(string: Data, string: DisplayName, Optional Boolean:locked)
    writer.write("Test Data", "Display", true)
Will write "Test Data" to a card, name it "Display" and lock it     from further writing, the same method works on RFID and MagStrip cards,
though the limit on string length is different from both, 64 characters for RFID, and 128 for MagStrip.
the first call to write will also assign the card a UUID to help identify your cards.


## Mag Card Reader

![](http://michi.pc-logix.com/2015-06-14_02-15-34.png)

Reads Mag Cards when right clicked.

### Methods:
Methods:
This block has no methods, it only queues signals when it is clicked with a MagStrip card.
The signal name is magData, it returns UUID, playerName, and Data.


## Entity Detector

Entity Detector allows you to detect any entities around the block
Methods:

    entity = component.os_entdetector
    entity.scanPlayers(optional int:1-64) Returns a table of detected entities, also queues a signal for each entity found "entityDetect",
    with name, range, x, y, z

    entity.scanEntities(optional int:1-64) Returns a table of detected entities, also queues a signal for each entity found "entityDetect",
    with name, range, x, y, z (This omits players, but can include dropped items)

## Door Controller

![](http://puu.sh/iTKTA/ac21673e3c.png)

Door Controller allows you to operate Security Doors. Can only be broken by a person in Creative or the person who placed it.

### Methods

    doorcontroller = component.os_door
    
    doorcontroller.toggle() Opens or Closes the Door
    doorcontroller.isOpen() Returns True if the door is open, False if it is closed

## Security Door

![](http://puu.sh/iTLd9/aeb1a85ce4.png)

Door that can only be operated using the Door Controller. Can only be broken by a person in Creative or the person who placed it.

## Data Block

![](http://puu.sh/iTM2S/691b0e0737.png)

Provides the functionality of a Data Card, but in block form.

###Methods

The methods are available on the OpenComputers Wiki: http://ocdoc.cil.li/component:data