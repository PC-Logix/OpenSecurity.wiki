## Magnetic Card Reader

![](https://i.imgur.com/cVOiDlQ.png)

Reads [Magnetic Cards](MagneticCard) when right clicked.

### Methods
```lua
setEventName(string eventName) 
-- Sets the event name returned when you click it with a card, default is magData
```

This block queues signals when it is clicked with a [Magnetic Cards](MagneticCard).
The signal name is magData, it returns playerName, data, UUID, locked.