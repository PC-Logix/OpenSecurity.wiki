## Biometric Reader

![](https://i.imgur.com/FGU3ZqW.png)

Sends an computer.signal / event when used by a player, the default event name is `bioReader` and contains the UUID of the player which used the reader.

### Example
```lua
event = require("event")
reader = require("component").os_biometric

function onRead(address, reader_uuid, player_uuid)
   print(player_uuid .. " entered!")
end

event.listen("bioReader", onRead)
```

### Methods
```lua
setEventName(String:name) -- changes the event name to the given argument
```