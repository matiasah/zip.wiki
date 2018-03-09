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
Returns: A table containing a list of entries.<br>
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
Returns: A file entry.<br>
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

---
<i>function</i> iterator = [[Archive]]:<b>GetDiskIterator</b>()<br>
Description: Iterate over all the archive's disks.<br>
Returns: A iterator function.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip") -- load the first disk
local newDisk1 = Archive:load("additional_disk_1.zip")
local newDisk2 = Archive:load("additional_disk_2.zip")

for Index, Archive in newArchive:GetDiskIterator() do
	-- Do something
end
```

---
<i>number</i> index = [[Archive]]:<b>AddDisk</b>([[Disk]] DiskObj)<br>

| Field | Description |
| ----- | ----------- |
| DiskObj | The [[Disk]] object to be added to the archive.

Description: Adds a disk to the archive.
Returns: The number of the disk that was added to the archive.
Usage:
```lua
local newArchive = Archive:new()
local newDisk = Disk:new()
local diskNumber = newArchive:AddDisk( newDisk )
```

---
[[Disk]] DiskObj = [[Archive]]:<b>RemoveDisk</b>(<i>number</i> Index)<br>

| Field | Description |
| ----- | ----------- |
| Index | The index (aka number) of the disk |

Description: Removes a disk from the archive.<br>
Returns: The removed disk.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local removedDisk = newArchive:RemoveDisk(0)
```

---
[[Disk]] DiskObj = [[Archive]]:<b>GetDisk</b>(<i>number</i> Index)<br>

| Field | Description |
| ----- | ----------- |
| Index | The index (aka number) of the disk |

Description: Gets a disk from the archive.<br>
Returns: The obtained disk.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local disk = newArchive:GetDisk(0)
```

---
<i>number</i> numberOfEntries = [[Archive]]:<b>GetNumberOfEntries</b>()<br>
Description: Gets the number of present entries in the archive (from all the disks).<br>
Returns: The number of entries in the zip archive.<br>
Usage:
```lua
local newArchive = Archive:read("my_existing_zip.zip")
local numberOfEntries = newArchive:GetNumberOfEntries()
```