# Importing
```lua
local zip = require("zip")
local Archive = require("zip.Archive")
```

# Constructor
```lua
local newArchive = Archive:new()
local newArchive = Archive:read("file_name_here.zip")
```

# Methods
Archive:<b>write</b>(<i>String|File</i> Handle, <i>Number</i> DiskIndex=1)<br>
Description: Writes a archive's disk into a file.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local existingEntry = newArchive:GetEntry("main.lua")

existingEntry:open()
existingEntry:write("\nHello world!")
existingEntry:close()

newArchive:write("output.zip")
```
