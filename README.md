-- TRIDOCTUS v2.0 PRO // Dandy's World 1.0 Complete Edition
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local VirtualInputManager = game:GetService("VirtualInputManager")
local VirtualUser = game:GetService("VirtualUser")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

if PlayerGui:FindFirstChild("tridoctus_pro") then
    PlayerGui.tridoctus_pro:Destroy()
end

local Config = {
    AutoSkillCheck = true,
    AutoCapsules = true,
    AutoItems = false,
    InstantInteract = true,
    AuraRange = 38,
    EspMonsters = true,
    EspMachines = true,
    EspCapsules = true,
    EspItems = true,
    EspPlayers = false,
    SpeedEnabled = false,
    WalkSpeed = 25,
    InfStamina = true,
    Noclip = false,
    DangerRadar = true,
    RadarDistance = 35,
    Fullbright = false,
    NoFog = false,
    AntiAFK = true
}

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "tridoctus_pro"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

local BubbleBtn = Instance.new("TextButton")
BubbleBtn.Name = "Bubble"
BubbleBtn.Size = UDim2.new(0, 50, 0, 50)
BubbleBtn.Position = UDim2.new(0.03, 0, 0.22, 0)
BubbleBtn.BackgroundColor3 = Color3.fromRGB(22, 28, 40)
BubbleBtn.Text = "TD"
BubbleBtn.TextColor3 = Color3.fromRGB(85, 175, 255)
BubbleBtn.Font = Enum.Font.GothamBlack
BubbleBtn.TextSize = 16
BubbleBtn.Visible = false
BubbleBtn.Active = true
BubbleBtn.Draggable = true
BubbleBtn.Parent = ScreenGui
Instance.new("UICorner", BubbleBtn).CornerRadius = UDim.new(1, 0)

local BubbleStroke = Instance.new("UIStroke")
BubbleStroke.Color = Color3.fromRGB(65, 145, 255)
BubbleStroke.Thickness = 2
BubbleStroke.Parent = BubbleBtn

local DangerBanner = Instance.new("Frame")
DangerBanner.Name = "DangerBanner"
DangerBanner.Size = UDim2.new(0, 320, 0, 32)
DangerBanner.Position = UDim2.new(0.5, -160, 0.03, 0)
DangerBanner.BackgroundColor3 = Color3.fromRGB(180, 30, 30)
DangerBanner.BackgroundTransparency = 0.15
DangerBanner.Visible = false
DangerBanner.Parent = ScreenGui
Instance.new("UICorner", DangerBanner).CornerRadius = UDim.new(0, 8)

local DangerText = Instance.new("TextLabel")
DangerText.Size = UDim2.new(1, 0, 1, 0)
DangerText.BackgroundTransparency = 1
DangerText.Text = "WARNING: TWISTED NEARBY!"
DangerText.TextColor3 = Color3.new(1, 1, 1)
DangerText.Font = Enum.Font.GothamBold
DangerText.TextSize = 13
DangerText.Parent = DangerBanner

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 360, 0, 290)
MainFrame.Position = UDim2.new(0.5, -180, 0.5, -145)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 18, 25)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 12)

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(55, 130, 235)
MainStroke.Thickness = 1.5
MainStroke.Parent = MainFrame

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 38)
Header.BackgroundColor3 = Color3.fromRGB(20, 25, 35)
Header.BorderSizePixel = 0
Header.Parent = MainFrame
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 12)

local HeaderFix = Instance.new("Frame")
HeaderFix.Size = UDim2.new(1, 0, 0, 10)
HeaderFix.Position = UDim2.new(0, 0, 1, -10)
HeaderFix.BackgroundColor3 = Color3.fromRGB(20, 25, 35)
HeaderFix.BorderSizePixel = 0
HeaderFix.Parent = Header

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, -80, 1, 0)
TitleLabel.Position = UDim2.new(0, 14, 0, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "TRIDOCTUS v2.0 PRO | DW 1.0"
TitleLabel.TextColor3 = Color3.fromRGB(90, 180, 255)
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextSize = 14
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.Parent = Header

local MinBtn = Instance.new("TextButton")
MinBtn.Size = UDim2.new(0, 26, 0, 26)
MinBtn.Position = UDim2.new(1, -62, 0, 6)
MinBtn.BackgroundColor3 = Color3.fromRGB(40, 48, 66)
MinBtn.Text = "-"
MinBtn.TextColor3 = Color3.new(1, 1, 1)
MinBtn.Font = Enum.Font.GothamBold
MinBtn.TextSize = 15
MinBtn.Parent = Header
Instance.new("UICorner", MinBtn).CornerRadius = UDim.new(0, 6)

local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 26, 0, 26)
CloseBtn.Position = UDim2.new(1, -32, 0, 6)
CloseBtn.BackgroundColor3 = Color3.fromRGB(195, 50, 50)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.new(1, 1, 1)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 13
CloseBtn.Parent = Header
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 6)

MinBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    BubbleBtn.Visible = true
end)

BubbleBtn.MouseButton1Click:Connect(function()
    BubbleBtn.Visible = false
    MainFrame.Visible = true
end)

CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0, 95, 1, -46)
Sidebar.Position = UDim2.new(0, 8, 0, 42)
Sidebar.BackgroundColor3 = Color3.fromRGB(20, 24, 34)
Sidebar.BorderSizePixel = 0
Sidebar.Parent = MainFrame
Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0, 8)

local SideLayout = Instance.new("UIListLayout")
SideLayout.Padding = UDim.new(0, 6)
SideLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
SideLayout.Parent = Sidebar

local SidePad = Instance.new("UIPadding")
SidePad.PaddingTop = UDim.new(0, 8)
SidePad.Parent = Sidebar

local ContentHolder = Instance.new("Frame")
ContentHolder.Size = UDim2.new(1, -116, 1, -46)
ContentHolder.Position = UDim2.new(0, 108, 0, 42)
ContentHolder.BackgroundColor3 = Color3.fromRGB(20, 24, 34)
ContentHolder.BorderSizePixel = 0
ContentHolder.Parent = MainFrame
Instance.new("UICorner", ContentHolder).CornerRadius = UDim.new(0, 8)

local Tabs = {}
local TabButtons = {}

local function CreateTab(tabName)
    local tabBtn = Instance.new("TextButton")
    tabBtn.Size = UDim2.new(1, -12, 0, 34)
    tabBtn.BackgroundColor3 = Color3.fromRGB(30, 36, 50)
    tabBtn.Text = tabName
    tabBtn.TextColor3 = Color3.fromRGB(190, 200, 220)
    tabBtn.Font = Enum.Font.GothamSemibold
    tabBtn.TextSize = 13
    tabBtn.Parent = Sidebar
    Instance.new("UICorner", tabBtn).CornerRadius = UDim.new(0, 7)

    local page = Instance.new("ScrollingFrame")
    page.Size = UDim2.new(1, -10, 1, -10)
    page.Position = UDim2.new(0, 5, 0, 5)
    page.BackgroundTransparency = 1
    page.ScrollBarThickness = 3
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.Visible = false
    page.Parent = ContentHolder

    local pageLayout = Instance.new("UIListLayout")
    pageLayout.Padding = UDim.new(0, 6)
    pageLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    pageLayout.Parent = page

    local pagePad = Instance.new("UIPadding")
    pagePad.PaddingTop = UDim.new(0, 4)
    pagePad.PaddingBottom = UDim.new(0, 6)
    pagePad.Parent = page

    tabBtn.MouseButton1Click:Connect(function()
        for name, p in pairs(Tabs) do
            p.Visible = false
            TabButtons[name].BackgroundColor3 = Color3.fromRGB(30, 36, 50)
            TabButtons[name].TextColor3 = Color3.fromRGB(190, 200, 220)
        end
        page.Visible = true
        tabBtn.BackgroundColor3 = Color3.fromRGB(45, 125, 230)
        tabBtn.TextColor3 = Color3.new(1, 1, 1)
    end)

    Tabs[tabName] = page
    TabButtons[tabName] = tabBtn
    return page
end
local function AddToggle(page, labelText, defaultVal, callback)
    local row = Instance.new("TextButton")
    row.Size = UDim2.new(1, -8, 0, 34)
    row.BackgroundColor3 = Color3.fromRGB(28, 34, 46)
    row.Text = ""
    row.AutoButtonColor = false
    row.Parent = page
    Instance.new("UICorner", row).CornerRadius = UDim.new(0, 7)

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -55, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = labelText
    lbl.TextColor3 = Color3.fromRGB(235, 240, 250)
    lbl.Font = Enum.Font.GothamSemibold
    lbl.TextSize = 12
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = row

    local badge = Instance.new("TextLabel")
    badge.Size = UDim2.new(0, 40, 0, 20)
    badge.Position = UDim2.new(1, -46, 0.5, -10)
    badge.BackgroundColor3 = defaultVal and Color3.fromRGB(45, 145, 245) or Color3.fromRGB(50, 58, 74)
    badge.Text = defaultVal and "ON" or "OFF"
    badge.TextColor3 = Color3.new(1, 1, 1)
    badge.Font = Enum.Font.GothamBold
    badge.TextSize = 11
    badge.Parent = row
    Instance.new("UICorner", badge).CornerRadius = UDim.new(0, 5)

    local state = defaultVal
    row.MouseButton1Click:Connect(function()
        state = not state
        badge.BackgroundColor3 = state and Color3.fromRGB(45, 145, 245) or Color3.fromRGB(50, 58, 74)
        badge.Text = state and "ON" or "OFF"
        callback(state)
    end)
end

local function AddStepper(page, labelText, minVal, maxVal, defaultVal, callback)
    local box = Instance.new("Frame")
    box.Size = UDim2.new(1, -8, 0, 36)
    box.BackgroundColor3 = Color3.fromRGB(28, 34, 46)
    box.Parent = page
    Instance.new("UICorner", box).CornerRadius = UDim.new(0, 7)

    local val = defaultVal
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -76, 1, 0)
    lbl.Position = UDim2.new(0, 10, 0, 0)
    lbl.BackgroundTransparency = 1
    lbl.Text = labelText .. ": " .. tostring(val)
    lbl.TextColor3 = Color3.fromRGB(235, 240, 250)
    lbl.Font = Enum.Font.GothamSemibold
    lbl.TextSize = 12
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = box

    local minus = Instance.new("TextButton")
    minus.Size = UDim2.new(0, 26, 0, 24)
    minus.Position = UDim2.new(1, -60, 0.5, -12)
    minus.BackgroundColor3 = Color3.fromRGB(45, 55, 75)
    minus.Text = "-"
    minus.TextColor3 = Color3.new(1, 1, 1)
    minus.Font = Enum.Font.GothamBold
    minus.TextSize = 14
    minus.Parent = box
    Instance.new("UICorner", minus).CornerRadius = UDim.new(0, 5)

    local plus = Instance.new("TextButton")
    plus.Size = UDim2.new(0, 26, 0, 24)
    plus.Position = UDim2.new(1, -30, 0.5, -12)
    plus.BackgroundColor3 = Color3.fromRGB(45, 125, 230)
    plus.Text = "+"
    plus.TextColor3 = Color3.new(1, 1, 1)
    plus.Font = Enum.Font.GothamBold
    plus.TextSize = 14
    plus.Parent = box
    Instance.new("UICorner", plus).CornerRadius = UDim.new(0, 5)

    minus.MouseButton1Click:Connect(function()
        val = math.max(minVal, val - 1)
        lbl.Text = labelText .. ": " .. tostring(val)
        callback(val)
    end)

    plus.MouseButton1Click:Connect(function()
        val = math.min(maxVal, val + 1)
        lbl.Text = labelText .. ": " .. tostring(val)
        callback(val)
    end)
end

local TabMain = CreateTab("Main")
local TabESP = CreateTab("ESP")
local TabPlayer = CreateTab("Player")
local TabMisc = CreateTab("Misc")

Tabs["Main"].Visible = true
TabButtons["Main"].BackgroundColor3 = Color3.fromRGB(45, 125, 230)
TabButtons["Main"].TextColor3 = Color3.new(1, 1, 1)

AddToggle(TabMain, "Auto SkillCheck (1.0 Bar/Circle)", Config.AutoSkillCheck, function(v) Config.AutoSkillCheck = v end)
AddToggle(TabMain, "Auto Collect Capsules & Ichor", Config.AutoCapsules, function(v) Config.AutoCapsules = v end)
AddToggle(TabMain, "Auto Collect Tapes & Heal Items", Config.AutoItems, function(v) Config.AutoItems = v end)
AddToggle(TabMain, "Instant Interact (No Hold)", Config.InstantInteract, function(v) Config.InstantInteract = v end)
AddStepper(TabMain, "Aura Radius (Studs)", 15, 50, Config.AuraRange, function(v) Config.AuraRange = v end)

AddToggle(TabESP, "Twisted Monsters + Names", Config.EspMonsters, function(v) Config.EspMonsters = v end)
AddToggle(TabESP, "Machines / Generators 1.0", Config.EspMachines, function(v) Config.EspMachines = v end)
AddToggle(TabESP, "Research Capsules & Ichor", Config.EspCapsules, function(v) Config.EspCapsules = v end)
AddToggle(TabESP, "Items / Tapes / Bandages", Config.EspItems, function(v) Config.EspItems = v end)
AddToggle(TabESP, "Other Toons (Players)", Config.EspPlayers, function(v) Config.EspPlayers = v end)

AddToggle(TabPlayer, "Enable Safe WalkSpeed", Config.SpeedEnabled, function(v)
    Config.SpeedEnabled = v
    if not v and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.WalkSpeed = 16
    end
end)
AddStepper(TabPlayer, "WalkSpeed (Max 27 Safe)", 16, 27, Config.WalkSpeed, function(v) Config.WalkSpeed = v end)
AddToggle(TabPlayer, "Infinite Stamina", Config.InfStamina, function(v) Config.InfStamina = v end)
AddToggle(TabPlayer, "Noclip (Walk Through Walls)", Config.Noclip, function(v) Config.Noclip = v end)
AddToggle(TabPlayer, "Twisted Proximity Radar", Config.DangerRadar, function(v)
    Config.DangerRadar = v
    if not v then DangerBanner.Visible = false end
end)

AddToggle(TabMisc, "Fullbright (No Blackout)", Config.Fullbright, function(v)
    Config.Fullbright = v
    if v then
        Lighting.Brightness = 2.5
        Lighting.ClockTime = 14
        Lighting.GlobalShadows = false
    else
        Lighting.GlobalShadows = true
    end
end)
AddToggle(TabMisc, "Remove Fog", Config.NoFog, function(v)
    Config.NoFog = v
    if v then Lighting.FogEnd = 100000 end
end)
AddToggle(TabMisc, "Anti-AFK Protection", Config.AntiAFK, function(v) Config.AntiAFK = v end)

local DebugBtn = Instance.new("TextButton")
DebugBtn.Size = UDim2.new(1, -8, 0, 32)
DebugBtn.BackgroundColor3 = Color3.fromRGB(70, 50, 130)
DebugBtn.Text = "Scan Active UI (SkillCheck Debug)"
DebugBtn.TextColor3 = Color3.new(1, 1, 1)
DebugBtn.Font = Enum.Font.GothamBold
DebugBtn.TextSize = 11
DebugBtn.Parent = TabMisc
Instance.new("UICorner", DebugBtn).CornerRadius = UDim.new(0, 7)

DebugBtn.MouseButton1Click:Connect(function()
    local activeUIs = {}
    for _, g in ipairs(PlayerGui:GetChildren()) do
        if g:IsA("ScreenGui") and g.Name ~= "tridoctus_pro" and g.Enabled then
            table.insert(activeUIs, g.Name)
        end
    end
    DebugBtn.Text = "Active: " .. table.concat(activeUIs, ", ")
    task.wait(5)
    DebugBtn.Text = "Scan Active UI (SkillCheck Debug)"
end)

local lastHitTime = 0
local function ExecuteSkillCheckHit()
    if tick() - lastHitTime < 0.38 then return end
    lastHitTime = tick()

    pcall(function()
        VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.Space, false, game)
        task.wait(0.02)
        VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.Space, false, game)
    end)

    for _, btn in ipairs(PlayerGui:GetDescendants()) do
        if btn:IsA("GuiButton") and btn.Visible then
            local bName = btn.Name:lower()
            if bName:find("skill") or bName:find("check") or bName:find("tap") or bName:find("action") or bName:find("press") then
                if typeof(firesignal) == "function" then
                    pcall(function()
                        firesignal(btn.MouseButton1Click)
                        firesignal(btn.Activated)
                    end)
                end
            end
        end
    end
end

RunService.RenderStepped:Connect(function()
    if not Config.AutoSkillCheck then return end

    for _, ui in ipairs(PlayerGui:GetDescendants()) do
        if (ui:IsA("Frame") or ui:IsA("ImageLabel")) and ui.Visible then
            local uName = ui.Name:lower()
            if uName:find("skill") or uName:find("check") or uName:find("minigame") or uName:find("timing") or uName:find("qte") then
                local cursor, zone = nil, nil
                for _, child in ipairs(ui:GetDescendants()) do
                    if child:IsA("GuiObject") and child.Visible then
                        local cName = child.Name:lower()
                        if cName:find("needle") or cName:find("line") or cName:find("cursor") or cName:find("marker") or cName:find("pointer") or cName:find("indicator") then
                            cursor = child
                        elseif cName:find("target") or cName:find("zone") or cName:find("gold") or cName:find("success") or cName:find("hit") or cName:find("white") or cName:find("safe") then
                            zone = child
                        end
                    end
                end

                if cursor and zone then
                    if cursor.AbsoluteSize.X <= 30 and zone.AbsoluteSize.X > 8 then
                        local curCenter = cursor.AbsolutePosition.X + (cursor.AbsoluteSize.X * 0.5)
                        local zStart = zone.AbsolutePosition.X
                        local zEnd = zStart + zone.AbsoluteSize.X
                        if curCenter >= zStart and curCenter <= zEnd then
                            ExecuteSkillCheckHit()
                        end
                    elseif math.abs((cursor.Rotation % 360) - (zone.Rotation % 360)) <= 12 then
                        ExecuteSkillCheckHit()
                    end
                end
            end
        end
    end
end)

task.spawn(function()
    while ScreenGui.Parent do
        task.wait(0.25)
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")

        for _, prompt in ipairs(workspace:GetDescendants()) do
            if prompt:IsA("ProximityPrompt") and prompt.Enabled then
                if Config.InstantInteract and prompt.HoldDuration > 0 then
                    prompt.HoldDuration = 0
                end

                if hrp and (Config.AutoCapsules or Config.AutoItems) then
                    local parent = prompt.Parent
                    local part = parent:IsA("BasePart") and parent or (parent:IsA("Model") and parent.PrimaryPart)
                    if part then
                        local dist = (hrp.Position - part.Position).Magnitude
                        if dist <= Config.AuraRange then
                            local fullInfo = (parent.Name .. " " .. prompt.ObjectText .. " " .. prompt.ActionText):lower()
                            local isMachineOrDoor = fullInfo:find("machine") or fullInfo:find("generator") or fullInfo:find("elevator") or fullInfo:find("door")

                            if not isMachineOrDoor then
                                local isCapsule = fullInfo:find("capsule") or fullInfo:find("research") or fullInfo:find("ichor")
                                if (isCapsule and Config.AutoCapsules) or (not isCapsule and Config.AutoItems) then
                                    if typeof(fireproximityprompt) == "function" then
                                        pcall(function() fireproximityprompt(prompt) end)
                                    end
                                end
                            end
                        end
                    end
                end
            end
        end
    end
end)

local function ApplyESP(model, enabled, color, textLabel)
    local hl = model:FindFirstChild("TD_Highlight")
    local bb = model:FindFirstChild("TD_Billboard")

    if enabled then
        if not hl then
            hl = Instance.new("Highlight")
            hl.Name = "TD_Highlight"
            hl.FillColor = color
            hl.OutlineColor = Color3.new(1, 1, 1)
            hl.FillTransparency = 0.45
            hl.Parent = model
        end
        if textLabel and not bb then
            bb = Instance.new("BillboardGui")
            bb.Name = "TD_Billboard"
            bb.Size = UDim2.new(0, 170, 0, 26)
            bb.StudsOffset = Vector3.new(0, 3.4, 0)
            bb.AlwaysOnTop = true
            bb.Parent = model

            local lbl = Instance.new("TextLabel")
            lbl.Size = UDim2.new(1, 0, 1, 0)
            lbl.BackgroundTransparency = 1
            lbl.Text = textLabel
            lbl.TextColor3 = color
            lbl.TextStrokeTransparency = 0.15
            lbl.Font = Enum.Font.GothamBold
            lbl.TextSize = 12
            lbl.Parent = bb
        end
    else
        if hl then hl:Destroy() end
        if bb then bb:Destroy() end
    end
end

task.spawn(function()
    while ScreenGui.Parent do
        task.wait(1.8)
        for _, obj in ipairs(workspace:GetDescendants()) do
            if obj:IsA("Model") and obj ~= LocalPlayer.Character then
                local nameLow = obj.Name:lower()

                if nameLow:find("twisted") or nameLow:find("monster") then
                    ApplyESP(obj, Config.EspMonsters, Color3.fromRGB(255, 45, 45), obj.Name)
                elseif nameLow:find("machine") or nameLow:find("generator") or (nameLow:find("ichor") and obj:FindFirstChildWhichIsA("ProximityPrompt", true)) then
                    ApplyESP(obj, Config.EspMachines, Color3.fromRGB(45, 240, 110), nil)
                elseif nameLow:find("capsule") or nameLow:find("research") then
                    ApplyESP(obj, Config.EspCapsules, Color3.fromRGB(0, 215, 255), obj.Name)
                elseif nameLow:find("tape") or nameLow:find("band") or nameLow:find("medkit") or nameLow:find("pop") or nameLow:find("item") then
                    ApplyESP(obj, Config.EspItems, Color3.fromRGB(255, 215, 0), obj.Name)
                elseif Players:GetPlayerFromCharacter(obj) then
                    ApplyESP(obj, Config.EspPlayers, Color3.fromRGB(160, 120, 255), obj.Name)
                end
            end
        end
    end
end)

RunService.Stepped:Connect(function()
    local char = LocalPlayer.Character
    if not char then return end

    local hum = char:FindFirstChild("Humanoid")
    if hum then
        if Config.SpeedEnabled then
            hum.WalkSpeed = Config.WalkSpeed
        end
        if Config.InfStamina then
            pcall(function()
                if char:GetAttribute("Stamina") ~= nil then
                    char:SetAttribute("Stamina", 100)
                end
                local stam = char:FindFirstChild("Stamina", true) or LocalPlayer:FindFirstChild("Stamina", true)
                if stam and (stam:IsA("NumberValue") or stam:IsA("IntValue")) then
                    stam.Value = 100
                end
            end)
        end
    end

    if Config.Noclip then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)

task.spawn(function()
    while ScreenGui.Parent do
        task.wait(0.4)
        if Config.DangerRadar and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local myPos = LocalPlayer.Character.HumanoidRootPart.Position
            local closestMonster, closestDist = nil, Config.RadarDistance

            for _, obj in ipairs(workspace:GetDescendants()) do
                if obj:IsA("Model") then
                    local n = obj.Name:lower()
                    if n:find("twisted") or n:find("monster") then
                        local root = obj.PrimaryPart or obj:FindFirstChild("HumanoidRootPart")
                        if root then
                            local d = (myPos - root.Position).Magnitude
                            if d < closestDist then
                                closestDist = d
                                closestMonster = obj.Name
                            end
                        end
                    end
                end
            end

            if closestMonster then
                DangerBanner.Visible = true
                DangerText.Text = string.format("DANGER: %s (%dm)", closestMonster, math.floor(closestDist))
            else
                DangerBanner.Visible = false
            end
        else
            DangerBanner.Visible = false
        end
    end
end)

LocalPlayer.Idled:Connect(function()
    if Config.AntiAFK then
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    end
end)


# Dandy
