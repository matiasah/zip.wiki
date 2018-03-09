# Class Description
This class can hold multiple [[File]]s.

# Importing
```lua
local zip = require("zip")
local Disk = require("zip.Disk")
```

# Constructor
Construct a disk out of nothing.<br>
```lua
local newDisk = Disk:new()
```
Construct a disk out of a file. (Note that using this method is not recommended, it is necessary to have a Archive in order to be able to write a [[Disk]] object)
```lua
local newDisk = Disk:read("my_existing_zip.zip")
```

# Methods
[[Disk]]:<b>write</b>(<i>String|File</i> Handle)<br>

| Field | Description |
| ----- | ----------- |
| Handle | The path to the file or the file object where this zip file is going to be written to |

Description: Writes a disk's contents into a zip file.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local newDisk = newArchive:GetDisk(0)

newDisk:write("my_existing_zip_copy.zip")
```

---
<i>table</i> entries = [[Disk]]:<b>GetFolderEntries</b>(<i>String</i> Source)<br>

| Field | Description |
| ----- | ----------- |
| Source | The folder on which you want to get all the entries from |

Description: Gets a list of file entries inside a folder.<br>
Returns: A table containing a list of [[File]] entries.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local newDisk = newArchive:GetDisk(0)

newDisk:GetFolderEntries("") -- Get all files/directories on the root folder
```

---
<i>number</i> index = [[Disk]]:<b>GetNumber</b>()<br>
Description: Get the number of the disk.<br>
Returns: The number of the disk.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local newDisk = newArchive:GetDisk(0)

print( newDisk:GetNumber() ) -- should print zero
```

---
<i>function</i> iterator = [[Disk]]:<b>GetEntryIterator</b>()<br>
Description: Iterate over all the disk's entries.<br>
Returns: The iterator function.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local newDisk = newArchive:GetDisk(0)

for Index, Entry in newDisk:GetEntryIterator() do
	-- Do something
end
```

---
[[File]] entry = [[Disk]]:<b>GetEntry</b>(<i>String</i> Path)<br>

| Field | Description |
| ----- | ----------- |
| Path | Path to the entry |

Description: Gets a disk's entry.<br>
Returns: The disk's entry as a [[File]] object.
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")
local entry = newDisk:GetEntry("main.lua")

-- Validate that the file exists
if entry then
	-- Open the file for writing/reading
	if entry:open() then
		-- Do something with the file
		-- Close the file
		entry:close()
	end
end
```

---
[[Disk]]:<b>PutEntry</b>([[File]] Entry)<br>

| Field | Description |
| ----- | ----------- |
| Entry | The entry object |

Description: Adds a entry to the disk.
Usage:
```lua
local newDisk = Disk:new()
local newFile = File:new()

-- The new file will be hashed by it's path (main.lua)
newFile:SetPath("main.lua")

newFile:open()
newFile:write("print('Hello world!')")
newFile:close()

-- Put the entry to the disk
newDisk:PutEntry(newFile)
```

---
[[File]] Entry = [[Disk]]:<b>RemoveEntry</b>(<i>String</i> Path)<br>

| Field | Description |
| ----- | ----------- |
| Path | Path to the entry |

Description: Removes a file entry from the disk.<br>
Returns: The removed entry.<br>
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")
local removedFile = newDisk:RemoveEntry("main.lua")
```

---
[[Disk]]:<b>SetComment</b>(<i>String</i> Comment)<br>

| Field | Description |
| ----- | ----------- |
| Comment | The comment to be set |

Description: Sets a comment on the disk.<br>
Usage:
```lua
local newDisk = Disk:new()

newDisk:SetComment("My disk's comment")
```

---
<i>String</i> Comment = [[Disk]]:<b>GetComment</b>()<br>
Description: Get the comment from a disk.<br>
Usage:
```
local newDisk = Disk:read("my_existing_zip.zip")

print( newDisk:GetComment() )
```

---
[[Archive]] archive = [[Disk]]:<b>GetArchive</b>()<br>
Description: Get the archive from which disk belongs to.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local newDisk = newArchive:GetDisk(0)

print( newDisk:GetArchive() ) -- should print something
```
```lua
local newDisk = Disk:read("my_existing_zip.zip")

print( newDisk:GetArchive() ) -- should print nil
```

---
<i>number</i> entries = [[Disk]]:<b>GetNumberOfEntries</b>()<br>
Description: Get the number of entries present on this disk.<br>
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")

print( newDisk:GetNumberOfEntries() )
```