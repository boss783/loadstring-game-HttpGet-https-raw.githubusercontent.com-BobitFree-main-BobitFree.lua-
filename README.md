# loadstring-game-HttpGet-https-raw.githubusercontent.com-BobitFree-main-BobitFree.lua-
Create script 
-- load UI Library
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- ui
local Window = Rayfield:CreateWindow({
    Name = "Bobit Free",
    LoadingTitle = "Bobit Free",
    LoadingSubtitle = "Script by Bobit",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "BobitFree", -- 
        FileName = "Settings"
    }
})

--  Tab Blatant 
local MainTab = Window:CreateTab("  Main", 4483362458) -- 

--  Section: Auto Parry
local AutoParry = MainTab:CreateSection("Auto Parry")

local ToggleParry = MainTab:CreateToggle({
    Name = "Enable Auto Parry",
    CurrentValue = false,
    Flag = "AutoParryToggle",
    Callback = function(Value)
        print("Auto Parry:", Value)
    end,
})

local DropdownType = MainTab:CreateDropdown({
    Name = "First Parry Type",
    Options = {"Left_Click", "Right_Click"},
    CurrentOption = "Left_Click",
    Flag = "ParryType",
    Callback = function(Option)
        print("Selected Type:", Option)
    end,
})

local SliderAccuracy = MainTab:CreateSlider({
    Name = "Parry Accuracy",
    Range = {0,100},
    Increment = 1,
    Suffix = "%",
    CurrentValue = 50,
    Flag = "ParryAccuracy",
    Callback = function(Value)
        print("Accuracy:", Value)
    end,
})

local SliderRage = MainTab:CreateSlider({
    Name = "Parry Rage",
    Range = {0,100},
    Increment = 1,
    CurrentValue = 30,
    Flag = "ParryRage",
    Callback = function(Value)
        print("Rage:", Value)
    end,
})

--  Auto Spam Parry
local SpamParry = MainTab:CreateSection("Spam Parry")

local ToggleSpam = MainTab:CreateToggle({
    Name = "Enable Spam Parry",
    CurrentValue = false,
    Flag = "SpamParryToggle",
    Callback = function(Value)
        print("Spam Parry:", Value)
    end,
})

local DropdownAct = MainTab:CreateDropdown({
    Name = "Activation Type",
    Options = {"Quadratic", "Linear", "Random"},
    CurrentOption = "Quadratic",
    Flag = "ActivationType",
    Callback = function(Option)
        print("Activation:", Option)
    end,
})

local SliderThreshold = MainTab:CreateSlider({
    Name = "Parry Threshold",
    Range = {0,100},
    Increment = 1,
    CurrentValue = 60,
    Flag = "ParryThreshold",
    Callback = function(Value)
        print("Threshold:", Value)
    end,
})
