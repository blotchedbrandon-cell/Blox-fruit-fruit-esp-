# Blox-fruit-fruit-esp-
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
-- KEY SYSTEM UI
-- ==========================================
local KeyFrame = Instance.new("Frame")
local KeyTitle = Instance.new("TextLabel")
local KeyInput = Instance.new("TextBox")
local KeySubmit = Instance.new("TextButton")
local KeyDiscord = Instance.new("TextButton")
local KeyCorner = Instance.new("UICorner")
local InputCorner = Instance.new("UICorner")
local SubmitCorner = Instance.new("UICorner")
local DiscordCorner = Instance.new("UICorner")

KeyFrame.Name = "KeyFrame"
KeyFrame.Parent = ScreenGui
KeyFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
KeyFrame.Position = UDim2.new(0.5, -125, 0.5, -80)
KeyFrame.Size = UDim2.new(0, 250, 0, 160)
KeyFrame.Active = true
KeyFrame.Draggable = true

KeyCorner.Parent = KeyFrame

KeyTitle.Name = "KeyTitle"
KeyTitle.Parent = KeyFrame
KeyTitle.BackgroundTransparency = 1
KeyTitle.Size = UDim2.new(1, 0, 0, 30)
KeyTitle.Font = Enum.Font.SourceSansBold
KeyTitle.Text = "Enter Key (Valid for 12 Hours)"
KeyTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyTitle.TextSize = 14.0

KeyInput.Name = "KeyInput"
KeyInput.Parent = KeyFrame
KeyInput.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
KeyInput.Position = UDim2.new(0.05, 0, 0.22, 0)
KeyInput.Size = UDim2.new(0.9, 0, 0, 30)
KeyInput.Font = Enum.Font.SourceSans
KeyInput.PlaceholderText = "Paste key here..."
KeyInput.Text = ""
KeyInput.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyInput.TextSize = 14.0

InputCorner.Parent = KeyInput

KeySubmit.Name = "KeySubmit"
KeySubmit.Parent = KeyFrame
KeySubmit.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
KeySubmit.Position = UDim2.new(0.05, 0, 0.48, 0)
KeySubmit.Size = UDim2.new(0.9, 0, 0, 30)
KeySubmit.Font = Enum.Font.SourceSansBold
KeySubmit.Text = "Verify"
KeySubmit.TextColor3 = Color3.fromRGB(255, 255, 255)
KeySubmit.TextSize = 14.0

SubmitCorner.Parent = KeySubmit

KeyDiscord.Name = "KeyDiscord"
KeyDiscord.Parent = KeyFrame
KeyDiscord.BackgroundColor3 = Color3.fromRGB(88, 101, 242)
KeyDiscord.Position = UDim2.new(0.05, 0, 0.74, 0)
KeyDiscord.Size = UDim2.new(0.9, 0, 0, 30)
KeyDiscord.Font = Enum.Font.SourceSansBold
KeyDiscord.Text = "Join Discord for Key"
KeyDiscord.TextColor3 = Color3.fromRGB(255, 255, 255)
KeyDiscord.TextSize = 14.0

DiscordCorner.Parent = KeyDiscord

-- ==========================================
-- MAIN CHEAT UI (Hidden initially)
-- ==========================================
local ToggleButton = Instance.new("TextButton")
local UICorner = Instance.new("UICorner")
local TPButton = Instance.new("TextButton")
local TPCorner = Instance.new("UICorner")

ToggleButton.Name = "ToggleButton"
ToggleButton.Parent = ScreenGui
ToggleButton.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
ToggleButton.Position = UDim2.new(0.05, 0, 0.4, 0)
ToggleButton.Size = UDim2.new(0, 120, 0, 45)
ToggleButton.Font = Enum.Font.SourceSansBold
ToggleButton.Text = "Fruit ESP: OFF"
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.TextSize = 14.0
ToggleButton.Active = true
ToggleButton.Draggable = true
ToggleButton.Visible = false

UICorner.Parent = ToggleButton

TPButton.Name = "TPButton"
TPButton.Parent = ToggleButton
TPButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
TPButton.Position = UDim2.new(0, 0, 1, 5)
TPButton.Size = UDim2.new(1, 0, 0, 40)
TPButton.Font = Enum.Font.SourceSansBold
TPButton.Text = "⚡ Teleport to Fruit"
TPButton.TextColor3 = Color3.fromRGB(255, 255, 255)
TPButton.TextSize = 14.0

TPCorner.Parent = TPButton

-- ==========================================
-- LOGIC & HANDLERS
-- ==========================================
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local espEnabled = false
local espObjects = {}

local flySpeed = 150 -- studs per second, uncalibrated; lower it if you still get pulled back
local noclipGraceSeconds = 5 -- after arriving, noclip stays on this long waiting for the pickup
local flying = false

local function unlockScript()
    KeyFrame:Destroy()
    ToggleButton.Visible = true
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
        KeySubmit.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
        task.wait(1.5)
        KeySubmit.Text = "Verify"
        KeySubmit.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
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

local function teleportToClosestFruit()
    if flying then return end

    local player = game.Players.LocalPlayer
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
        TPButton.Text = "❌ No Fruits Found!"
        TPButton.TextColor3 = Color3.fromRGB(255, 100, 100)
        task.wait(1.5)
        TPButton.Text = "⚡ Teleport to Fruit"
        TPButton.TextColor3 = Color3.fromRGB(255, 255, 255)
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
    TPButton.TextColor3 = Color3.fromRGB(255, 255, 255)
end

ToggleButton.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    if espEnabled then
        ToggleButton.Text = "Fruit ESP: ON"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
        updateEsp()
    else
        ToggleButton.Text = "Fruit ESP: OFF"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
        removeEsp()
    end
end)

TPButton.MouseButton1Click:Connect(function()
    teleportToClosestFruit()
end)

game.Workspace.ChildAdded:Connect(function(child)
    if espEnabled and (child.Name:find("Fruit") or (child:IsA("Tool") and child.Name:find("Fruit"))) then
        task.wait(0.5)
        createEsp(child)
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
