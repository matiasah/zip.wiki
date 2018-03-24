# Introduction
Hello, this is my ZIP library for löve. It uses the MIT license so you can use it for almost any project.<br>

# Features
* Reading/Writing ZIP files.
* Deflate file compression/decompression.
* WinRAR's file timestamp formula.
* Archive with multiple disks (zip entries).

# Classes
* [[Archive]]
* [[Disk]]
* [[File]]

# Class Diagram
* [[Class Diagram]]

# Demo
This short demo creates a zip file with a file named 'main.lua' which contains 'print('Hello world!')', and saves the zip file with the name 'test.zip'.
```lua
local zip = require("zip")
local File = require("zip.File")
local Archive = require("zip.Archive")
local Disk = require("zip.Disk")

local newArchive = Archive:new()
local newDisk = Disk:new()

newArchive:AddDisk( newDisk )

local newFile = File:new()

newFile:SetPath("main.lua")
newFile:open()
newFile:write("print('Hello world!')")
newFile:close()

newDisk:PutEntry( newFile )

newArchive:write("test.zip")
```