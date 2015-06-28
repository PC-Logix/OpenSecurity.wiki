# Blocks

## OSAlarm

Computer or Redstone controlled though right now there is no way to change the alarm sound outside of computer control.

### Methods:
    alarm = component.OSAlarm

    alarm.setAlarm("klaxon2") Allows you to change the alarm played, 
    the default config is klaxon1 and klaxon2 and the default sound is klaxon1

    alarm.setRange(15-150) Sets the range in blocks from the alarm block, allowed range is 15 - 150
    alarm.activate() It.. activates the alarm.
    alarm.listSounds() returns a table of configured alarms.
    alarm.deactivate() It.. deactivates the alarm.

## RFID Reader Block

RFID Reader Block you to read RFID Cards in a players inventory

### Methods
    rfid = components.OSRFIDReader
    rfid.scan(optional int:1-64) Scans for all players within range default is 16 blocks, if you specify an
    integer it will scan that area, large areas can cause lag.
    This will not return the data directly it will queue a signal with the name rfidData 3 parameters will be
    returned, the playername, range to the player, and the data from the RFID Card.
    The max range is configurable in the mod's config file, though the maximum is 64 blocks even there.