# Class Description
This class can hold multiple [[Disk]]s (zip archives) and work as a single zip archive.<br>

# Importing
```lua
local zip = require("zip")
local Archive = require("zip.Archive")
```

# Constructor
Creating a new archive out of nothing.
```lua
local newArchive = Archive:new()
```
Creating a new archive out of a existing file.
```lua
local newArchive = Archive:read("file_name_here.zip")
```

# Methods
[[Archive]]:<b>write</b>(<i>String|File</i> Handle, <i>Number</i> DiskIndex=0)<br>

| Field  | Description |
| ------ | ----------- |
| Handle | Path to file or love File object destination to write to |
| DiskIndex | Index of the disk whose data is going to be written |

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
---
[[Disk]] newDisk = [[Archive]]:<b>load</b>(<i>String|File</i> Handle)<br>

| Field  | Description |
| ------ | ----------- |
| Handle | Path to file or love File object destination to load from |

Description: Loads a .zip file contents into a existing archive, but in separate disks.<br>
Returns: The new loaded disk from a .zip file.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local newDisk = newArchive:load("another_existing_zip.zip")
```
---
<i>table</i> entries = [[Archive]]:<b>GetFolderEntries</b>(<i>String</i> Folder)<br>

| Field  | Description |
| ------ | ----------- |
| Folder | Path to the folder where you want to obtain files from |

Description: Gets all entries in a folder.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local entries = newArchive:GetFolderEntries("") -- root folder
```
---
[[File]] entry = [[Archive]]:<b>GetEntry</b>(<i>String</i> Path)<br>

| Field | Description |
| ----- | ----------- |
| Path  | Path to the file |

Description: Get a file object inside the archive, by it's path.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local newFile = Archive:GetEntry("main.lua")

-- Validate if the file exists
if newFile then
	-- Open the file for reading and writing
	if newFile:open() then
		-- Do something
		-- Close the file
		newFile:close()
	end
end
```