local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- Global state
local Enabled = false
local Speed = 100

-- Create ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "DexterUI"
screenGui.IgnoreGuiInset = true
screenGui.Parent = PlayerGui
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Dexter toggle button
local dexterToggle = Instance.new("TextButton")
dexterToggle.Name = "DexterToggle"
dexterToggle.Text = "Dexter\nMorgan"
dexterToggle.Size = UDim2.new(0, 100, 0, 100)
dexterToggle.Position = UDim2.new(0, 20, 0.5, -50)
dexterToggle.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
dexterToggle.TextColor3 = Color3.new(1, 1, 1)
dexterToggle.TextScaled = true
dexterToggle.Font = Enum.Font.FredokaOne
dexterToggle.Parent = screenGui
dexterToggle.Active = true
dexterToggle.Draggable = true

local dexterUICorner = Instance.new("UICorner")
dexterUICorner.CornerRadius = UDim.new(1, 0)
dexterUICorner.Parent = dexterToggle

-- Main UI Frame (initially hidden)
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainUI"
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.Position = UDim2.new(0.5, 0, 0.5, 0)
mainFrame.Size = UDim2.new(0.46, 0, 0.67, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(197, 197, 197)
mainFrame.BackgroundTransparency = 0.65
mainFrame.BorderSizePixel = 0
mainFrame.Visible = false
mainFrame.Parent = screenGui

local mainUICorner = Instance.new("UICorner")
mainUICorner.CornerRadius = UDim.new(0.05, 0)
mainUICorner.Parent = mainFrame

-- Inner frame
local innerFrame = Instance.new("Frame")
innerFrame.Name = "InnerFrame"
innerFrame.Size = UDim2.new(0.95, 0, 0.93, 0)
innerFrame.Position = UDim2.new(0.025, 0, 0.035, 0)
innerFrame.BackgroundColor3 = Color3.fromRGB(197, 197, 197)
innerFrame.BackgroundTransparency = 0.5
innerFrame.BorderSizePixel = 0
innerFrame.Parent = mainFrame

local innerUICorner = Instance.new("UICorner")
innerUICorner.CornerRadius = UDim.new(0.05, 0)
innerUICorner.Parent = innerFrame

-- Top bar with close button and title
local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(0.94, 0, 0.12, 0)
topBar.Position = UDim2.new(0.03, 0, 0.035, 0)
topBar.BackgroundColor3 = Color3.fromRGB(169, 169, 169)
topBar.BackgroundTransparency = 0.3
topBar.BorderSizePixel = 0
topBar.Parent = innerFrame

local topBarUICorner = Instance.new("UICorner")
topBarUICorner.CornerRadius = UDim.new(0.2, 0)
topBarUICorner.Parent = topBar

local closeBtn = Instance.new("TextButton")
closeBtn.Text = "x"
closeBtn.TextColor3 = Color3.fromRGB(255, 0, 0)
closeBtn.BackgroundTransparency = 1
closeBtn.Size = UDim2.new(0.1, 0, 1.15, 0)
closeBtn.Position = UDim2.new(0.9, 0, -0.07, 0)
closeBtn.Font = Enum.Font.FredokaOne
closeBtn.TextScaled = true
closeBtn.Parent = topBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Text = "example"
titleLabel.TextColor3 = Color3.new(1, 1, 1)
titleLabel.BackgroundTransparency = 1
titleLabel.Size = UDim2.new(0.54, 0, 0.7, 0)
titleLabel.Position = UDim2.new(0.02, 0, 0.07, 0)
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Font = Enum.Font.FredokaOne
titleLabel.TextScaled = true
titleLabel.Parent = topBar

-- Tab frame on left
local tabFrame = Instance.new("Frame")
tabFrame.Size = UDim2.new(0.145, 0, 0.75, 0)
tabFrame.Position = UDim2.new(0.035, 0, 0.19, 0)
tabFrame.BackgroundColor3 = Color3.fromRGB(169, 169, 169)
tabFrame.BackgroundTransparency = 0.3
tabFrame.BorderSizePixel = 0
tabFrame.Parent = innerFrame

local tabUICorner = Instance.new("UICorner")
tabUICorner.CornerRadius = UDim.new(0.1, 0)
tabUICorner.Parent = tabFrame

-- Page frame on right
local pageFrame = Instance.new("Frame")
pageFrame.Size = UDim2.new(0.765, 0, 0.75, 0)
pageFrame.Position = UDim2.new(0.2, 0, 0.19, 0)
pageFrame.BackgroundColor3 = Color3.fromRGB(169, 169, 169)
pageFrame.BackgroundTransparency = 0.3
pageFrame.BorderSizePixel = 0
pageFrame.Parent = innerFrame

local pageUICorner = Instance.new("UICorner")
pageUICorner.CornerRadius = UDim.new(0.05, 0)
pageUICorner.Parent = pageFrame

-- ScrollingFrame inside page for content
local scrolling = Instance.new("ScrollingFrame")
scrolling.Size = UDim2.new(1, 0, 1, 0)
scrolling.Position = UDim2.new(0.015, 0, 0.025, 0)
scrolling.BackgroundTransparency = 1
scrolling.BorderSizePixel = 0
scrolling.CanvasSize = UDim2.new(0, 0, 2, 0)
scrolling.ScrollBarThickness = 6
scrolling.Parent = pageFrame

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0.03, 0)
listLayout.Parent = scrolling

-- Function to apply speed to player
local function applySpeed()
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildWhichIsA("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = Enabled and Speed or 16
        end
    end
end

-- Close button hides main UI
closeBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = false
end)

-- Dexter toggle shows/hides main UI
dexterToggle.MouseButton1Click:Connect(function()
    mainFrame.Visible = not mainFrame.Visible
    if mainFrame.Visible then
        hideAllPages()
        randomPage.Visible = true
    end
end)

-- Create "Random Features" tab button
local randomTabBtn = Instance.new("TextButton")
randomTabBtn.Size = UDim2.new(1, 0, 0, 60)
randomTabBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
randomTabBtn.TextColor3 = Color3.new(1, 1, 1)
randomTabBtn.Font = Enum.Font.FredokaOne
randomTabBtn.TextScaled = true
randomTabBtn.Text = "Random\nFeatures"
randomTabBtn.Parent = tabFrame

local randomTabUICorner = Instance.new("UICorner")
randomTabUICorner.CornerRadius = UDim.new(0.1, 0)
randomTabUICorner.Parent = randomTabBtn

-- Page frame for Random Features content
local randomPage = Instance.new("Frame")
randomPage.Size = UDim2.new(1, 0, 0, 120)
randomPage.BackgroundTransparency = 1
randomPage.Parent = scrolling
randomPage.Visible = false

-- Speed toggle frame inside randomPage
local speedToggleFrame = Instance.new("Frame")
speedToggleFrame.Size = UDim2.new(1, 0, 0, 60)
speedToggleFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
speedToggleFrame.BackgroundTransparency = 0.2
speedToggleFrame.Parent = randomPage

local speedToggleLabel = Instance.new("TextLabel")
speedToggleLabel.Size = UDim2.new(0.3, 0, 1, 0)
speedToggleLabel.BackgroundTransparency = 1
speedToggleLabel.Text = "Speed:"
speedToggleLabel.TextColor3 = Color3.new(1, 1, 1)
speedToggleLabel.TextScaled = true
speedToggleLabel.Font = Enum.Font.FredokaOne
speedToggleLabel.TextXAlignment = Enum.TextXAlignment.Left
speedToggleLabel.Parent = speedToggleFrame

local speedToggleButton = Instance.new("TextButton")
speedToggleButton.Size = UDim2.new(0.2, 0, 0.7, 0)
speedToggleButton.Position = UDim2.new(0.35, 0, 0.15, 0)
speedToggleButton.BackgroundColor3 = Enabled and Color3.fromRGB(0, 170, 255) or Color3.fromRGB(170, 0, 0)
speedToggleButton.TextColor3 = Color3.new(1, 1, 1)
speedToggleButton.Font = Enum.Font.FredokaOne
speedToggleButton.TextScaled = true
speedToggleButton.Text = Enabled and "ON" or "OFF"
speedToggleButton.Parent = speedToggleFrame
speedToggleButton.AutoButtonColor = false

local speedInput = Instance.new("TextBox")
speedInput.Size = UDim2.new(0.25, 0, 0.7, 0)
speedInput.Position = UDim2.new(0.6, 0, 0.15, 0)
speedInput.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
speedInput.TextColor3 = Color3.new(1, 1, 1)
speedInput.Font = Enum.Font.FredokaOne
speedInput.TextScaled = true
speedInput.Text = tostring(Speed)
speedInput.ClearTextOnFocus = false
speedInput.PlaceholderText = "Enter speed"
speedInput.Parent = speedToggleFrame

-- Update toggle button UI
local function updateSpeedToggle(state)
    Enabled = state
    speedToggleButton.BackgroundColor3 = state and Color3.fromRGB(0, 170, 255) or Color3.fromRGB(170, 0, 0)
    speedToggleButton.Text = state and "ON" or "OFF"
    applySpeed()
end

speedToggleButton.MouseButton1Click:Connect(function()
    updateSpeedToggle(not Enabled)
end)

speedInput.FocusLost:Connect(function(enterPressed)
    local val = tonumber(speedInput.Text)
    if val and val > 0 then
        Speed = val
        applySpeed()
    else
        speedInput.Text = tostring(Speed)
    end
end)

-- Hide all pages function
local function hideAllPages()
    for _, child in pairs(scrolling:GetChildren()) do
        if child:IsA("Frame") then
            child.Visible = false
        end
    end
end

-- Show Random Features page when tab clicked
randomTabBtn.MouseButton1Click:Connect(function()
    hideAllPages()
    randomPage.Visible = true
end)

-- Show Random Features tab content by default when main UI opens
dexterToggle.MouseButton1Click:Connect(function()
    if mainFrame.Visible then
        hideAllPages()
        randomPage.Visible = true
    end
end)

-- Apply speed immediately (in case Enabled was true on script start)
applySpeed()

-- Re-apply speed when character respawns
LocalPlayer.CharacterAdded:Connect(function(character)
    character:WaitForChild("Humanoid", 5)
    applySpeed()
end)
