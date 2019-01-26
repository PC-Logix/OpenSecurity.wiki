## Security Terminal

![](https://i.imgur.com/0y5OZhf.png)

allows you to protect the blocks in an area from getting mined by unauthorized users

### Methods

    isEnabled():boolean; Returns the status of the block
    addUser(String:Password, String:Username):boolean; Adds the Minecraft User as an allowed user.
    delUser(String:Username):boolean; Removes the Minecraft User as an allowed user.
    setPassword(String:password):boolean; Sets the block password, required to enable/disable and other actions
    toggleParticle():boolean; Switches particles to show the corners of the protected area
    setRange(Int:range):boolean; Sets the range of the protction area 8*range max 4 min 1, increasing range increases energy cost.
    enable(String:password):boolean; Enables the block, requires the correct password
    disable(String:password):boolean; Disables the block, requires the correct password
    getAllowedUsers(String:password):boolean; returns a comma delimited string of current allowed users.