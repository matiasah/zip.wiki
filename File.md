# Class Description
A representation for file objects contained by a zip.

# Importing
```lua
local zip = require("zip")
local File = require("zip.File")
```

# Constructor
Create a empty file without name/path.
```lua
local newFile = File:new()
```

# Methods
[[File]]:<b>SetPath</b>(<i>String</i> Path)<br>

| Field | Description |
| ----- | ----------- |
| Path | The path of the file |

Description: Sets the path of a file.<br>
Usage:
```lua
local newFile = File:new()

newFile:SetPath("path/to/my/file.lua")
```

---
<i>String</i> Path = [[File]]:<b>GetPath</b>()<br>
Description: Gets the path of a file object.<br>
Returns: The path of the file object.<br>
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")
local file = newDisk:GetEntry("main.lua")

print( file:GetPath() ) -- Should print 'main.lua'
```

---
<i>String</i> Name = [[File]]:<b>GetName</b>()<br>
Description: Gets the name of a file object.<br>
Returns: The name of the file object.<br>
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")
local file = newDisk:GetEntry("path/to/folder/main.lua")

print( file:GetName() ) -- Should print 'main.lua'
```

---
<i>String</i> Source = [[File]]:<b>GetSource</b>()<br>
Description: Gets the source of a file object.<br>
Returns: The source of the file object.<br>
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")
local file = newDisk:GetEntry("path/to/folder/main.lua")

print( file:GetSource() ) -- Should print 'path/to/folder'
```

---
[[File]]:<b>SetComment</b>(<i>String</i> Comment)<br>

| Field | Description |
| ----- | ----------- |
| Comment | The comment of the file |

Description: Sets a comment on a file object.<br>
Usage:
```lua
local newFile = File:new()

newFile:SetPath("main.lua") -- Never forget to set the file path
newFile:SetComment("Some comment goes here") -- Set the file's comment
```

---
<i>String</i> Comment = [[File]]:<b>GetComment</b>()<br>
Description: Gets the current comment of a file object.<br>
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")
local file = newDisk:GetEntry("main.lua")

print( file:GetComment() ) -- Should print file's comment if it has one
```

---
<i>boolean</i> success, <i>string</i> error = [[File]]:<b>open</b>()<br>
Description: Opens the file for reading and writing.<br>
Returns: True if it opened the file. False if it didn't, followed by the error.<br>
Usage:
```lua
local newFile = File:new()

newFile:SetPath("main.lua")

if newFile:open() then
	-- Do something
end
```

---
<i>boolean</i> success, <i>string</i> error = [[File]]:<b>close</b>()<br>
Description: Compresses and closes a opened file.<br>
Returns: True if it closed the file. Flase if it didn't, followed by the error.<br>
Usage:
```lua
local newFile = File:new()

newFile:SetPath("main.lua")

if newFile:open() then
	-- Do something
	newFile:write("Hello world!")
	-- Close the file
	newFile:close()
end
```
---
[[File]]:<b>flush</b>()<br>
Description: Flush the file contents.

---
<i>String</i> Name = [[File]]:<b>getFilename</b>()<br>
Description: Gets the name of a file.<br>
Returns: The name of the file.<br>

---
<i>String</i> mode = [[File]]:<b>getMode</b>()<br>
Description: Gets the mode of a file.<br>
Returns: "rw" if the file is opened, "c" if it's closed.<br>

---
<i>number</i> size = [[File]]:<b>getSize</b>()<br>
Description: Gets the size of a file.<br>
Returns: The size of the file.<br>

---
<i>boolean</i> eof = [[File]]:<b>isEOF</b>()<br>
Description: Tells if the file reached it's end.<br>
Returns: True if it reached it's end, otherwise false.<br>

---
<i>function</i> iterator = [[File]]:<b>lines</b>()<br>

Description: Iterates over a file's lines.<br>
Returns: A iterator function.<br>
Usage:
```lua
local newDisk = Disk:read("my_existing_zip.zip")
local file = newDisk:GetEntry("main.lua")

-- Open the file
if file:open() then
	-- Iterate over the file's lines
	for line in file:lines() do
		-- Do something with every line
	end
end
```

---
<i>String</i> data = [[File]]:<b>read</b>(<i>Number|String</i> Size)<br>

| Field | Description |
| ----- | ----------- |
| Size | The size of the data to read, 'all' or '*a' if you want to read the file completely |

Description: Reads data from a file.<br>
Returns: The data read from the file.<br>

---
[[File]]:<b>seek</b>(<i>number</i> Position)<br>
Description: Seeks the position of the file to a point.<br>

---
<i>number</i> Position = [[File]]:<b>tell</b>()<br>
Description: Gets the current position on the file.<br>
Returns: The position on the file.<br>

---
[[File]]:<b>write</b>(<i>String</i> Data)<br>

| Field | Description |
| ----- | ----------- |
| Data | The data to be written |

Description: Writes data into a file object.<br>