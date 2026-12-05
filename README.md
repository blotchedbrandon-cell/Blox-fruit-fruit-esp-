# Blox-fruit-fruit-esp-
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local VirtualUser = game:GetService("VirtualUser")
local UserInputService = game:GetService("UserInputService")

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "FruitESPGui"
ScreenGui.Parent = game:GetService("CoreGui")
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- ==========================================
-- CONFIGURATION & AUTO-LOAD SYSTEM
-- ==========================================
local validKeys = {
    ["key12345"] = true,
    ["Key12345"] = true,
    ["Brandon"] = true,
    ["brandon"] = true
}
local discordLink = "https://discord.gg/h2vy4FdTBb"
local fileName = "FruitESP_KeySave.txt"
local expireTimeSeconds = 43200 -- 12 hours in seconds

-- ==========================================
-- UI THEME & HELPERS
-- ==========================================
local Theme = {
    Background = Color3.fromRGB(18, 18, 24),
    Surface = Color3.fromRGB(28, 28, 36),
    SurfaceLight = Color3.fromRGB(38, 40, 52),
    Outline = Color3.fromRGB(52, 54, 70),
    Accent = Color3.fromRGB(88, 101, 242),
    Success = Color3.fromRGB(67, 181, 129),
    Danger = Color3.fromRGB(237, 66, 69),
    Text = Color3.fromRGB(240, 240, 245),
    SubText = Color3.fromRGB(150, 152, 168),
    SwitchOff = Color3.fromRGB(64, 66, 82)
}

local function addCorner(obj, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius)
    c.Parent = obj
    return c
end

local function addStroke(obj, color, thickness)
    local s = Instance.new("UIStroke")
    s.Color = color
    s.Thickness = thickness or 1
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Parent = obj
    return s
end

local function addPadding(obj, px)
    local p = Instance.new("UIPadding")
    p.PaddingTop = UDim.new(0, px)
    p.PaddingBottom = UDim.new(0, px)
    p.PaddingLeft = UDim.new(0, px)
    p.PaddingRight = UDim.new(0, px)
    p.Parent = obj
    return p
end

local function newLabel(parent, text, size, color, bold)
    local l = Instance.new("TextLabel")
    l.BackgroundTransparency = 1
    l.Text = text
    l.TextSize = size
    l.TextColor3 = color
    l.Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.Parent = parent
    return l
end

-- Mouse and touch dragging (handle moves target)
local function makeDraggable(handle, target)
    local dragging, dragStart, startPos = false, nil, nil

    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = target.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            target.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y
            )
        end
    end)
end

local function newButton(parent, text, color)
    local b = Instance.new("TextButton")
    b.AutoButtonColor = true
    b.BackgroundColor3 = color
    b.Text = text
    b.TextColor3 = Theme.Text
    b.TextSize = 14
    b.Font = Enum.Font.GothamBold
    b.BorderSizePixel = 0
    b.Parent = parent
    addCorner(b, 8)
    return b
end

-- ==========================================
-- KEY SYSTEM UI
-- ==========================================
local KeyFrame = Instance.new("Frame")
KeyFrame.Name = "KeyFrame"
KeyFrame.Parent = ScreenGui
KeyFrame.AnchorPoint = Vector2.new(0.5, 0.5)
KeyFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
KeyFrame.Size = UDim2.new(0, 280, 0, 214)
KeyFrame.BackgroundColor3 = Theme.Background
KeyFrame.BorderSizePixel = 0
addCorner(KeyFrame, 12)
addStroke(KeyFrame, Theme.Outline, 1)

local KeyAccent = Instance.new("Frame")
KeyAccent.Parent = KeyFrame
KeyAccent.BackgroundColor3 = Theme.Accent
KeyAccent.BorderSizePixel = 0
KeyAccent.Size = UDim2.new(1, -32, 0, 3)
KeyAccent.Position = UDim2.new(0, 16, 0, 0)
addCorner(KeyAccent, 2)

local KeyTitle = newLabel(KeyFrame, "Fruit ESP", 18, Theme.Text, true)
KeyTitle.Name = "KeyTitle"
KeyTitle.Position = UDim2.new(0, 16, 0, 14)
KeyTitle.Size = UDim2.new(1, -32, 0, 24)

local KeySub = newLabel(KeyFrame, "Enter your key (valid for 12 hours)", 12, Theme.SubText, false)
KeySub.Position = UDim2.new(0, 16, 0, 38)
KeySub.Size = UDim2.new(1, -32, 0, 16)

local KeyInput = Instance.new("TextBox")
KeyInput.Name = "KeyInput"
KeyInput.Parent = KeyFrame
KeyInput.BackgroundColor3 = Theme.Surface
KeyInput.BorderSizePixel = 0
KeyInput.Position = UDim2.new(0, 16, 0, 66)
KeyInput.Size = UDim2.new(1, -32, 0, 36)
KeyInput.Font = Enum.Font.Gotham
KeyInput.PlaceholderText = "Paste key here..."
KeyInput.PlaceholderColor3 = Theme.SubText
KeyInput.Text = ""
KeyInput.TextColor3 = Theme.Text
KeyInput.TextSize = 14
KeyInput.ClearTextOnFocus = false
addCorner(KeyInput, 8)
addStroke(KeyInput, Theme.Outline, 1)

local KeySubmit = newButton(KeyFrame, "Verify", Theme.Accent)
KeySubmit.Name = "KeySubmit"
KeySubmit.Position = UDim2.new(0, 16, 0, 112)
KeySubmit.Size = UDim2.new(1, -32, 0, 38)

local KeyDiscord = newButton(KeyFrame, "Join Discord for Key", Theme.SurfaceLight)
KeyDiscord.Name = "KeyDiscord"
KeyDiscord.Position = UDim2.new(0, 16, 0, 160)
KeyDiscord.Size = UDim2.new(1, -32, 0, 38)
addStroke(KeyDiscord, Theme.Outline, 1)

makeDraggable(KeyFrame, KeyFrame)

-- ==========================================
-- MAIN UI (hidden until the key is accepted)
-- ==========================================
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.Position = UDim2.new(0.04, 0, 0.35, 0)
MainFrame.Size = UDim2.new(0, 230, 0, 0)
MainFrame.AutomaticSize = Enum.AutomaticSize.Y
MainFrame.BackgroundColor3 = Theme.Background
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Visible = false
addCorner(MainFrame, 12)
addStroke(MainFrame, Theme.Outline, 1)

local MainLayout = Instance.new("UIListLayout")
MainLayout.SortOrder = Enum.SortOrder.LayoutOrder
MainLayout.Parent = MainFrame

local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Parent = MainFrame
Header.LayoutOrder = 0
Header.Size = UDim2.new(1, 0, 0, 42)
Header.BackgroundColor3 = Theme.Surface
Header.BorderSizePixel = 0

local HeaderDot = Instance.new("Frame")
HeaderDot.Parent = Header
HeaderDot.BackgroundColor3 = Theme.Accent
HeaderDot.BorderSizePixel = 0
HeaderDot.Size = UDim2.new(0, 8, 0, 8)
HeaderDot.Position = UDim2.new(0, 14, 0.5, -4)
addCorner(HeaderDot, 4)

local HeaderTitle = newLabel(Header, "Fruit ESP", 15, Theme.Text, true)
HeaderTitle.Position = UDim2.new(0, 30, 0, 0)
HeaderTitle.Size = UDim2.new(1, -80, 1, 0)

local MinButton = Instance.new("TextButton")
MinButton.Parent = Header
MinButton.BackgroundColor3 = Theme.SurfaceLight
MinButton.BorderSizePixel = 0
MinButton.Size = UDim2.new(0, 26, 0, 26)
MinButton.Position = UDim2.new(1, -38, 0.5, -13)
MinButton.Text = "–"
MinButton.TextColor3 = Theme.Text
MinButton.TextSize = 16
MinButton.Font = Enum.Font.GothamBold
addCorner(MinButton, 6)

local Body = Instance.new("Frame")
Body.Name = "Body"
Body.Parent = MainFrame
Body.LayoutOrder = 1
Body.Size = UDim2.new(1, 0, 0, 0)
Body.AutomaticSize = Enum.AutomaticSize.Y
Body.BackgroundTransparency = 1
addPadding(Body, 10)

local BodyLayout = Instance.new("UIListLayout")
BodyLayout.SortOrder = Enum.SortOrder.LayoutOrder
BodyLayout.Padding = UDim.new(0, 8)
BodyLayout.Parent = Body

-- Animated on/off switch row. Returns the click button and a function to set the visual state.
local function createToggle(text, order)
    local row = Instance.new("Frame")
    row.Parent = Body
    row.LayoutOrder = order
    row.Size = UDim2.new(1, 0, 0, 40)
    row.BackgroundColor3 = Theme.Surface
    row.BorderSizePixel = 0
    addCorner(row, 8)

    local label = newLabel(row, text, 14, Theme.Text, false)
    label.Position = UDim2.new(0, 12, 0, 0)
    label.Size = UDim2.new(1, -70, 1, 0)

    local track = Instance.new("Frame")
    track.Parent = row
    track.BackgroundColor3 = Theme.SwitchOff
    track.BorderSizePixel = 0
    track.Size = UDim2.new(0, 40, 0, 20)
    track.Position = UDim2.new(1, -52, 0.5, -10)
    addCorner(track, 10)

    local knob = Instance.new("Frame")
    knob.Parent = track
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.Size = UDim2.new(0, 16, 0, 16)
    knob.Position = UDim2.new(0, 2, 0.5, -8)
    addCorner(knob, 8)

    local click = Instance.new("TextButton")
    click.Parent = row
    click.BackgroundTransparency = 1
    click.Size = UDim2.new(1, 0, 1, 0)
    click.Text = ""

    local info = TweenInfo.new(0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    local function setState(on)
        TweenService:Create(track, info, {BackgroundColor3 = on and Theme.Success or Theme.SwitchOff}):Play()
        TweenService:Create(knob, info, {Position = on and UDim2.new(0, 22, 0.5, -8) or UDim2.new(0, 2, 0.5, -8)}):Play()
    end

    return click, setState
end

local EspClick, setEspVisual = createToggle("Fruit ESP", 1)
local AutoClick, setAutoVisual = createToggle("Auto TP on spawn", 2)
local WaterClick, setWaterVisual = createToggle("Walk on water", 3)

local TPButton = newButton(Body, "⚡ Teleport to Fruit", Theme.SurfaceLight)
TPButton.Name = "TPButton"
TPButton.LayoutOrder = 4
TPButton.Size = UDim2.new(1, 0, 0, 42)
addStroke(TPButton, Theme.Accent, 1)

-- Spawn timer row at the bottom of the panel
local TimerRow = Instance.new("Frame")
TimerRow.Name = "TimerRow"
TimerRow.Parent = Body
TimerRow.LayoutOrder = 5
TimerRow.Size = UDim2.new(1, 0, 0, 50)
TimerRow.BackgroundColor3 = Theme.Surface
TimerRow.BorderSizePixel = 0
addCorner(TimerRow, 8)

local TimerLabel = newLabel(TimerRow, "Next fruit in ~--:--", 15, Theme.Text, true)
TimerLabel.Position = UDim2.new(0, 0, 0, 6)
TimerLabel.Size = UDim2.new(1, 0, 0, 22)
TimerLabel.TextXAlignment = Enum.TextXAlignment.Center

local TimerSub = newLabel(TimerRow, "", 11, Theme.SubText, false)
TimerSub.Position = UDim2.new(0, 0, 0, 29)
TimerSub.Size = UDim2.new(1, 0, 0, 16)
TimerSub.TextXAlignment = Enum.TextXAlignment.Center

makeDraggable(Header, MainFrame)

local minimized = false
MinButton.MouseButton1Click:Connect(function()
    minimized = not minimized
    Body.Visible = not minimized
    MinButton.Text = minimized and "+" or "–"
end)

-- ==========================================
-- LOGIC & HANDLERS
-- ==========================================
local LocalPlayer = Players.LocalPlayer

local espEnabled = false
local espObjects = {}

local flySpeed = 300 -- studs per second, uncalibrated; if you get pulled back, lower it (try 250, then 150)
local noclipGraceSeconds = 5 -- after arriving, noclip stays on this long waiting for the pickup
local flying = false

-- Spawn timer. Intervals and despawn time come from the Blox Fruits wiki and game description.
-- Assumptions (unverified): the cycle starts at server start, and "weekend" means Saturday/Sunday in UTC.
local weekdayIntervalSeconds = 3600
local weekendIntervalSeconds = 2700
local fruitLifetimeSeconds = 1200
local spawnDebounceSeconds = 30 -- fruits appearing within this window count as one spawn event
local lastSpawnServerTime = nil -- Workspace.DistributedGameTime at the last spawn this script saw

local function serverNow()
    return game.Workspace.DistributedGameTime
end

local function currentInterval()
    local wday = os.date("!*t").wday -- 1 = Sunday, 7 = Saturday
    if wday == 1 or wday == 7 then
        return weekendIntervalSeconds
    end
    return weekdayIntervalSeconds
end

local autoTeleportEnabled = false
local pendingAuto = false -- a fruit spawned while a flight was running

local waterWalkEnabled = false
local waterPlatform = nil
local waterConn = nil

local antiAfkStarted = false

-- Anti-AFK: answers the Idled event so the client is not kicked for inactivity
local function startAntiAfk()
    if antiAfkStarted then return end
    antiAfkStarted = true
    LocalPlayer.Idled:Connect(function()
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new(0, 0))
        end)
    end)
end

local function unlockScript()
    KeyFrame:Destroy()
    MainFrame.Visible = true
    startAntiAfk()
end

-- Key System verification click handler
KeySubmit.MouseButton1Click:Connect(function()
    local enteredKey = KeyInput.Text
    if validKeys[enteredKey] then
        if writefile then
            pcall(function()
                -- Saves the key string and the current os time stamp separated by a comma
                writefile(fileName, enteredKey .. "," .. tostring(os.time()))
            end)
        end
        unlockScript()
    else
        KeySubmit.Text = "❌ Invalid Key!"
        KeySubmit.BackgroundColor3 = Theme.Danger
        task.wait(1.5)
        KeySubmit.Text = "Verify"
        KeySubmit.BackgroundColor3 = Theme.Accent
    end
end)

-- Clipboard Copy Action Listener
KeyDiscord.MouseButton1Click:Connect(function()
    if setclipboard then
        setclipboard(discordLink)
        KeyDiscord.Text = "📋 Link Copied!"
        task.wait(2)
        KeyDiscord.Text = "Join Discord for Key"
    else
        KeyDiscord.Text = "❌ Clipboard not supported!"
        task.wait(2)
        KeyDiscord.Text = "Join Discord for Key"
    end
end)

local function createEsp(fruit)
    if not fruit:FindFirstChild("FruitESP") then
        local billboard = Instance.new("BillboardGui")
        billboard.Name = "FruitESP"
        billboard.AlwaysOnTop = true
        billboard.Size = UDim2.new(0, 100, 0, 50)
        billboard.Adornee = fruit
        billboard.Parent = fruit

        local textLabel = Instance.new("TextLabel")
        textLabel.Parent = billboard
        textLabel.BackgroundTransparency = 1
        textLabel.Size = UDim2.new(1, 0, 1, 0)
        textLabel.Text = fruit.Name
        textLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
        textLabel.TextStrokeTransparency = 0
        textLabel.Font = Enum.Font.SourceSansBold
        textLabel.TextSize = 16

        table.insert(espObjects, billboard)
    end
end

local function removeEsp()
    for _, obj in pairs(espObjects) do
        if obj then obj:Destroy() end
    end
    espObjects = {}
end

local function updateEsp()
    removeEsp()
    if espEnabled then
        for _, v in pairs(game.Workspace:GetChildren()) do
            if v.Name:find("Fruit") or (v:IsA("Tool") and v.Name:find("Fruit")) then
                createEsp(v)
            end
        end
    end
end

local function findFruitPart(obj)
    if obj:IsA("BasePart") then return obj end
    return obj:FindFirstChild("Handle") or obj:FindFirstChildWhichIsA("BasePart", true)
end

-- silent = true: no "No Fruits Found" message (used by Auto TP)
local function teleportToClosestFruit(silent)
    if flying then return end

    local player = LocalPlayer
    local character = player.Character
    local rootPart = character and character:FindFirstChild("HumanoidRootPart")
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    if not rootPart or not humanoid or humanoid.Health <= 0 then return end

    local targetPart, targetFruit, shortest = nil, nil, math.huge
    for _, v in pairs(game.Workspace:GetChildren()) do
        if v.Name:find("Fruit") then
            local part = findFruitPart(v)
            if part then
                local d = (part.Position - rootPart.Position).Magnitude
                if d < shortest then
                    shortest, targetPart, targetFruit = d, part, v
                end
            end
        end
    end

    if not targetPart then
        if silent then return end
        TPButton.Text = "❌ No Fruits Found!"
        TPButton.TextColor3 = Color3.fromRGB(255, 100, 100)
        task.wait(1.5)
        TPButton.Text = "⚡ Teleport to Fruit"
        TPButton.TextColor3 = Theme.Text
        return
    end

    flying = true
    TPButton.Text = "Flying (Noclip)..."
    TPButton.TextColor3 = Color3.fromRGB(255, 255, 0)

    local originalCollide = {}
    local pickedUp = false
    local connections = {}

    local goal = targetPart.CFrame * CFrame.new(0, 3, 0)
    local duration = math.max((goal.Position - rootPart.Position).Magnitude / flySpeed, 0.1)
    local tween = TweenService:Create(rootPart, TweenInfo.new(duration, Enum.EasingStyle.Linear), {CFrame = goal})

    local function markPickedUp()
        if pickedUp then return end
        pickedUp = true
        tween:Cancel()
    end

    -- Noclip: remember each part's original CanCollide, then force it off every physics step
    table.insert(connections, RunService.Stepped:Connect(function()
        rootPart.AssemblyLinearVelocity = Vector3.zero
        for _, p in ipairs(character:GetDescendants()) do
            if p:IsA("BasePart") then
                if originalCollide[p] == nil then
                    originalCollide[p] = p.CanCollide
                end
                p.CanCollide = false
            end
        end
    end))

    -- Pickup detection (assumption, not confirmed for Blox Fruits):
    -- the fruit leaves Workspace, or a Tool with "Fruit" in its name appears on you.
    table.insert(connections, targetFruit.AncestryChanged:Connect(function()
        if not targetFruit:IsDescendantOf(game.Workspace) then markPickedUp() end
    end))
    local function onToolAdded(child)
        if child:IsA("Tool") and child.Name:find("Fruit") then markPickedUp() end
    end
    local backpack = player:FindFirstChildOfClass("Backpack")
    if backpack then table.insert(connections, backpack.ChildAdded:Connect(onToolAdded)) end
    table.insert(connections, character.ChildAdded:Connect(onToolAdded))

    table.insert(connections, humanoid.Died:Connect(function()
        pickedUp = true
        tween:Cancel()
    end))

    tween:Play()
    tween.Completed:Wait()

    -- Arrived without a pickup yet: keep noclip on for a limited time while waiting for it
    local waited = 0
    while not pickedUp and waited < noclipGraceSeconds do
        task.wait(0.1)
        waited += 0.1
    end

    for _, c in ipairs(connections) do c:Disconnect() end

    for part, wasCollidable in pairs(originalCollide) do
        if part.Parent then
            part.CanCollide = wasCollidable
        end
    end

    rootPart.AssemblyLinearVelocity = Vector3.zero
    flying = false
    TPButton.Text = "⚡ Teleport to Fruit"
    TPButton.TextColor3 = Theme.Text

    -- A fruit spawned during this flight: go again
    if autoTeleportEnabled and pendingAuto then
        pendingAuto = false
        task.spawn(function() teleportToClosestFruit(true) end)
    end
end

-- Walk on water: an invisible platform follows you at the water surface.
-- Assumption: the sea is terrain water, or a part with "water" in its name.
local function setWaterWalk(on)
    waterWalkEnabled = on
    if waterConn then
        waterConn:Disconnect()
        waterConn = nil
    end
    if waterPlatform then
        waterPlatform:Destroy()
        waterPlatform = nil
    end
    if not on then return end

    local platform = Instance.new("Part")
    platform.Name = "WaterWalkPlatform"
    platform.Anchored = true
    platform.CanCollide = true
    platform.CanQuery = false
    platform.CanTouch = false
    platform.Transparency = 1
    platform.Size = Vector3.new(14, 1, 14)
    waterPlatform = platform

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.IgnoreWater = false

    waterConn = RunService.Heartbeat:Connect(function()
        local character = LocalPlayer.Character
        local root = character and character:FindFirstChild("HumanoidRootPart")
        if not root then
            platform.Parent = nil
            return
        end

        params.FilterDescendantsInstances = {character, platform}
        local result = game.Workspace:Raycast(root.Position + Vector3.new(0, 5, 0), Vector3.new(0, -200, 0), params)

        local isWater = result and (result.Material == Enum.Material.Water
            or result.Instance.Name:lower():find("water") ~= nil)

        if isWater then
            platform.CFrame = CFrame.new(root.Position.X, result.Position.Y - 0.5, root.Position.Z)
            platform.Parent = game.Workspace
        else
            platform.Parent = nil
        end
    end)
end

EspClick.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    setEspVisual(espEnabled)
    if espEnabled then
        updateEsp()
    else
        removeEsp()
    end
end)

TPButton.MouseButton1Click:Connect(function()
    teleportToClosestFruit()
end)

AutoClick.MouseButton1Click:Connect(function()
    autoTeleportEnabled = not autoTeleportEnabled
    pendingAuto = false
    setAutoVisual(autoTeleportEnabled)
end)

WaterClick.MouseButton1Click:Connect(function()
    setWaterWalk(not waterWalkEnabled)
    setWaterVisual(waterWalkEnabled)
end)

game.Workspace.ChildAdded:Connect(function(child)
    if espEnabled and (child.Name:find("Fruit") or (child:IsA("Tool") and child.Name:find("Fruit"))) then
        task.wait(0.5)
        createEsp(child)
    end
end)

-- Auto TP: when a fruit spawns, wait for its parts to load, then fly to the closest fruit
game.Workspace.ChildAdded:Connect(function(child)
    if not autoTeleportEnabled or not child.Name:find("Fruit") then return end

    for _ = 1, 8 do
        if not child.Parent then return end
        if findFruitPart(child) then break end
        task.wait(0.25)
    end
    if not child.Parent or not autoTeleportEnabled then return end

    if flying then
        pendingAuto = true
    else
        teleportToClosestFruit(true)
    end
end)

-- Spawn timer: remember when a fruit appeared so the countdown can sync to it
game.Workspace.ChildAdded:Connect(function(child)
    if not child.Name:find("Fruit") then return end

    local now = serverNow()
    if lastSpawnServerTime and (now - lastSpawnServerTime) < spawnDebounceSeconds then return end
    lastSpawnServerTime = now
end)

local function formatTime(seconds)
    seconds = math.max(0, math.floor(seconds))
    local h = math.floor(seconds / 3600)
    local m = math.floor((seconds % 3600) / 60)
    local s = seconds % 60
    if h > 0 then
        return string.format("%d:%02d:%02d", h, m, s)
    end
    return string.format("%02d:%02d", m, s)
end

task.spawn(function()
    while task.wait(1) do
        local now = serverNow()
        local interval = currentInterval()
        local remaining, sub

        if lastSpawnServerTime then
            local sinceSpawn = now - lastSpawnServerTime
            remaining = interval - (sinceSpawn % interval)
            if sinceSpawn < fruitLifetimeSeconds then
                sub = "Fruit despawns in " .. formatTime(fruitLifetimeSeconds - sinceSpawn)
            else
                sub = "Synced to last seen spawn"
            end
        else
            remaining = interval - (now % interval)
            sub = "Estimate from server start (unverified)"
        end

        TimerLabel.Text = "Next fruit in ~" .. formatTime(remaining)
        TimerSub.Text = sub
    end
end)

task.spawn(function()
    while task.wait(5) do
        if espEnabled then
            updateEsp()
        end
    end
end)

-- Validation & Expiry Auto-load routine
if readfile and isfile then
    if isfile(fileName) then
        local fileContent = readfile(fileName)
        -- Split saved content into key and generation timestamp string
        local data = string.split(fileContent, ",")

        if data[1] and data[2] then
            local savedKey = data[1]
            local savedTime = tonumber(data[2]) or 0
            local currentTime = os.time()

            -- Confirm key authenticity and that the time limit has not passed
            if validKeys[savedKey] and (currentTime - savedTime) < expireTimeSeconds then
                unlockScript()
            elseif delfile then
                -- Purge file layout cache clear target if old data found
                pcall(function() delfile(fileName) end)
            end
        end
    end
end
