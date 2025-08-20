-- 🦆 DUCK HUB v1.0 (FINAL)
-- Tabs + Scroll + Fly (hold up/down) + Music (ID/Play/Stop/Volume) + FPS GUI (white/black text)
-- Color picker riêng cho Main GUI & Logo, giữ speed khi chết, GUI draggable

--// SERVICES
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RS = game:GetService("RunService")
local SoundService = game:GetService("SoundService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local HRP = character:WaitForChild("HumanoidRootPart")
local Humanoid = character:WaitForChild("Humanoid")

--// ROOT GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "DuckHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = player:WaitForChild("PlayerGui")

-- Logo (toggle main)
local Logo = Instance.new("TextButton")
Logo.Name = "DuckLogo"
Logo.Size = UDim2.new(0, 120, 0, 45)
Logo.Position = UDim2.new(0, 10, 0, 10)
Logo.Text = "🦆 DUCK HUB v1.0"
Logo.BackgroundColor3 = Color3.fromRGB(255,255,255)
Logo.TextColor3 = Color3.fromRGB(0,0,0)
Logo.Font = Enum.Font.GothamBold
Logo.TextSize = 14
Logo.AutoButtonColor = true
Logo.Draggable = true
Logo.Active = true
Logo.Parent = ScreenGui
Instance.new("UICorner", Logo).CornerRadius = UDim.new(0, 8)

-- Main GUI (window)
local MainFrame = Instance.new("Frame")
MainFrame.Name = "Main"
MainFrame.Size = UDim2.new(0, 320, 0, 350) -- gọn hơn
MainFrame.Position = UDim2.new(0.25, 0, 0.25, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(245,245,245)
MainFrame.BackgroundTransparency = 0.05
MainFrame.Visible = false
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 12)

-- Title bar
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 36)
Title.BackgroundTransparency = 1
Title.Text = "🦆 DUCK HUB v1.0"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.TextColor3 = Color3.fromRGB(0,0,0)
Title.Parent = MainFrame

-- Nút thu nhỏ MainFrame (ẩn khung)
local Minimize = Instance.new("TextButton")
Minimize.Size = UDim2.new(0, 28, 0, 28)
Minimize.Position = UDim2.new(1, -35, 0, 4)
Minimize.Text = "-"
Minimize.Font = Enum.Font.GothamBold
Minimize.TextSize = 18
Minimize.TextColor3 = Color3.fromRGB(0,0,0)
Minimize.BackgroundColor3 = Color3.fromRGB(220,220,220)
Minimize.Parent = MainFrame
Instance.new("UICorner", Minimize).CornerRadius = UDim.new(1,0)

Minimize.MouseButton1Click:Connect(function()
	MainFrame.Visible = false
end)

-- Tabs header
local Tabs = Instance.new("Frame")
Tabs.Size = UDim2.new(1, -20, 0, 32)
Tabs.Position = UDim2.new(0, 10, 0, 40)
Tabs.BackgroundTransparency = 1
Tabs.Parent = MainFrame

local tabLayout = Instance.new("UIListLayout", Tabs)
tabLayout.FillDirection = Enum.FillDirection.Horizontal
tabLayout.Padding = UDim.new(0, 8)
tabLayout.SortOrder = Enum.SortOrder.LayoutOrder

local function mkTabBtn(txt)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(0, 96, 1, 0)
	b.Text = txt
	b.Font = Enum.Font.GothamBold
	b.TextSize = 14
	b.BackgroundColor3 = Color3.fromRGB(230,230,230)
	b.TextColor3 = Color3.fromRGB(0,0,0)
	b.AutoButtonColor = true
	b.Parent = Tabs
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
	return b
end

local btnFly = mkTabBtn("✈️ Fly")
local btnMusic = mkTabBtn("🎵 Music")
local btnOthers = mkTabBtn("⚙️ Others")

-- Tab pages (scrolling)
local function mkPage()
	local s = Instance.new("ScrollingFrame")
	s.Size = UDim2.new(1, -20, 1, -90)
	s.Position = UDim2.new(0, 10, 0, 78)
	s.CanvasSize = UDim2.new(0,0,0,0)
	s.ScrollBarThickness = 6
	s.AutomaticCanvasSize = Enum.AutomaticSize.Y
	s.BackgroundTransparency = 1
	s.Visible = false
	s.Parent = MainFrame
	local l = Instance.new("UIListLayout", s)
	l.Padding = UDim.new(0, 8)
	l.SortOrder = Enum.SortOrder.LayoutOrder
	return s
end

local PageFly = mkPage()
local PageMusic = mkPage()
local PageOthers = mkPage()

local function showTab(t)
	PageFly.Visible = false
	PageMusic.Visible = false
	PageOthers.Visible = false
	t.Visible = true
end
showTab(PageFly)

btnFly.MouseButton1Click:Connect(function() showTab(PageFly) end)
btnMusic.MouseButton1Click:Connect(function() showTab(PageMusic) end)
btnOthers.MouseButton1Click:Connect(function() showTab(PageOthers) end)

-- Toggle Main with Logo
Logo.MouseButton1Click:Connect(function()
	MainFrame.Visible = not MainFrame.Visible
end)

---------------------------------------------------------------------
-- FLY SYSTEM
---------------------------------------------------------------------
local flying = false
local flySpeed = 50
local flyUp, flyDown = false, false

local function StartFly()
	flying = true
	Humanoid.PlatformStand = true
end

local function StopFly()
	flying = false
	Humanoid.PlatformStand = false
	HRP.Velocity = Vector3.zero
end

-- giữ đứng yên khi thả nút (chỉ set velocity khi flying)
RS.RenderStepped:Connect(function()
	if flying then
		local moveDir = Humanoid.MoveDirection
		local vel = Vector3.new(moveDir.X, 0, moveDir.Z) * flySpeed
		if flyUp then vel += Vector3.new(0, flySpeed, 0) end
		if flyDown then vel += Vector3.new(0, -flySpeed, 0) end
		HRP.Velocity = vel
	end
end)

-- Reset khi respawn (giữ speed)
player.CharacterAdded:Connect(function(char)
	character = char
	HRP = character:WaitForChild("HumanoidRootPart")
	Humanoid = character:WaitForChild("Humanoid")
	StopFly()
end)

-- Fly UI (PageFly)
local FlyToggle = Instance.new("TextButton")
FlyToggle.Size = UDim2.new(1, -10, 0, 38)
FlyToggle.Text = "✈️ Toggle Fly"
FlyToggle.Font = Enum.Font.Gotham
FlyToggle.TextSize = 16
FlyToggle.BackgroundColor3 = Color3.fromRGB(230,230,230)
FlyToggle.TextColor3 = Color3.fromRGB(0,0,0)
FlyToggle.Parent = PageFly
Instance.new("UICorner", FlyToggle).CornerRadius = UDim.new(0, 8)

FlyToggle.MouseButton1Click:Connect(function()
	if flying then
		StopFly()
		FlyToggle.Text = "✈️ Toggle Fly"
	else
		StartFly()
		FlyToggle.Text = "🟢 Flying"
	end
end)

local SpeedLabel = Instance.new("TextLabel")
SpeedLabel.Size = UDim2.new(1, -10, 0, 26)
SpeedLabel.BackgroundTransparency = 1
SpeedLabel.Text = "Speed: "..flySpeed
SpeedLabel.Font = Enum.Font.GothamBold
SpeedLabel.TextSize = 14
SpeedLabel.TextColor3 = Color3.fromRGB(0,0,0)
SpeedLabel.Parent = PageFly

local SpeedPlus = Instance.new("TextButton")
SpeedPlus.Size = UDim2.new(0.48, 0, 0, 36)
SpeedPlus.Text = "+ Speed"
SpeedPlus.Font = Enum.Font.Gotham
SpeedPlus.TextSize = 16
SpeedPlus.BackgroundColor3 = Color3.fromRGB(200,255,200)
SpeedPlus.TextColor3 = Color3.fromRGB(0,0,0)
SpeedPlus.Parent = PageFly
Instance.new("UICorner", SpeedPlus).CornerRadius = UDim.new(0, 8)

local SpeedMinus = Instance.new("TextButton")
SpeedMinus.Size = UDim2.new(0.48, 0, 0, 36)
SpeedMinus.Text = "- Speed"
SpeedMinus.Font = Enum.Font.Gotham
SpeedMinus.TextSize = 16
SpeedMinus.BackgroundColor3 = Color3.fromRGB(255,200,200)
SpeedMinus.TextColor3 = Color3.fromRGB(0,0,0)
SpeedMinus.Parent = PageFly
Instance.new("UICorner", SpeedMinus).CornerRadius = UDim.new(0, 8)

SpeedPlus.MouseButton1Click:Connect(function()
	flySpeed += 10
	SpeedLabel.Text = "Speed: "..flySpeed
end)
SpeedMinus.MouseButton1Click:Connect(function()
	if flySpeed > 10 then
		flySpeed -= 10
		SpeedLabel.Text = "Speed: "..flySpeed
	end
end)

local UpBtn = Instance.new("TextButton")
UpBtn.Size = UDim2.new(0.48, 0, 0, 36)
UpBtn.Text = "⬆️ Up (hold)"
UpBtn.BackgroundColor3 = Color3.fromRGB(200,200,255)
UpBtn.TextColor3 = Color3.fromRGB(0,0,0)
UpBtn.Font = Enum.Font.Gotham
UpBtn.TextSize = 16
UpBtn.Parent = PageFly
Instance.new("UICorner", UpBtn).CornerRadius = UDim.new(0, 8)

local DownBtn = Instance.new("TextButton")
DownBtn.Size = UDim2.new(0.48, 0, 0, 36)
DownBtn.Text = "⬇️ Down (hold)"
DownBtn.BackgroundColor3 = Color3.fromRGB(200,200,255)
DownBtn.TextColor3 = Color3.fromRGB(0,0,0)
DownBtn.Font = Enum.Font.Gotham
DownBtn.TextSize = 16
DownBtn.Parent = PageFly
Instance.new("UICorner", DownBtn).CornerRadius = UDim.new(0, 8)

-- giữ để bay; thả để đứng yên (trên PC + mobile)
UpBtn.MouseButton1Down:Connect(function() flyUp = true end)
UpBtn.MouseButton1Up:Connect(function() flyUp = false end)
UpBtn.TouchLongPress:Connect(function(_,state) if state == Enum.LongPressState.End then flyUp = false end end)

DownBtn.MouseButton1Down:Connect(function() flyDown = true end)
DownBtn.MouseButton1Up:Connect(function() flyDown = false end)
DownBtn.TouchLongPress:Connect(function(_,state) if state == Enum.LongPressState.End then flyDown = false end end)

---------------------------------------------------------------------
-- MUSIC SYSTEM (PageMusic)
---------------------------------------------------------------------
local musicVolume = 0.5
local currentSound : Sound? = nil

local VolLabel = Instance.new("TextLabel")
VolLabel.Size = UDim2.new(1, -10, 0, 26)
VolLabel.BackgroundTransparency = 1
VolLabel.Text = ("Volume: %.1f"):format(musicVolume)
VolLabel.Font = Enum.Font.GothamBold
VolLabel.TextSize = 14
VolLabel.TextColor3 = Color3.fromRGB(0,0,0)
VolLabel.Parent = PageMusic

local MusicBox = Instance.new("TextBox")
MusicBox.Size = UDim2.new(1, -10, 0, 36)
MusicBox.PlaceholderText = "Nhập ID nhạc (số)..."
MusicBox.Text = ""
MusicBox.BackgroundColor3 = Color3.fromRGB(240,240,240)
MusicBox.TextColor3 = Color3.fromRGB(0,0,0)
MusicBox.Font = Enum.Font.Gotham
MusicBox.TextSize = 14
MusicBox.ClearTextOnFocus = false
MusicBox.Parent = PageMusic
Instance.new("UICorner", MusicBox).CornerRadius = UDim.new(0, 8)

local PlayBtn = Instance.new("TextButton")
PlayBtn.Size = UDim2.new(0.48, 0, 0, 36)
PlayBtn.Text = "▶️ Play"
PlayBtn.BackgroundColor3 = Color3.fromRGB(200,255,200)
PlayBtn.TextColor3 = Color3.fromRGB(0,0,0)
PlayBtn.Font = Enum.Font.Gotham
PlayBtn.TextSize = 16
PlayBtn.Parent = PageMusic
Instance.new("UICorner", PlayBtn).CornerRadius = UDim.new(0, 8)

local StopBtn = Instance.new("TextButton")
StopBtn.Size = UDim2.new(0.48, 0, 0, 36)
StopBtn.Text = "⏹️ Stop"
StopBtn.BackgroundColor3 = Color3.fromRGB(255,200,200)
StopBtn.TextColor3 = Color3.fromRGB(0,0,0)
StopBtn.Font = Enum.Font.Gotham
StopBtn.TextSize = 16
StopBtn.Parent = PageMusic
Instance.new("UICorner", StopBtn).CornerRadius = UDim.new(0, 8)

local VolUp = Instance.new("TextButton")
VolUp.Size = UDim2.new(0.48, 0, 0, 36)
VolUp.Text = "+ Volume"
VolUp.BackgroundColor3 = Color3.fromRGB(200,255,200)
VolUp.TextColor3 = Color3.fromRGB(0,0,0)
VolUp.Font = Enum.Font.Gotham
VolUp.TextSize = 16
VolUp.Parent = PageMusic
Instance.new("UICorner", VolUp).CornerRadius = UDim.new(0, 8)

local VolDown = Instance.new("TextButton")
VolDown.Size = UDim2.new(0.48, 0, 0, 36)
VolDown.Text = "- Volume"
VolDown.BackgroundColor3 = Color3.fromRGB(255,200,200)
VolDown.TextColor3 = Color3.fromRGB(0,0,0)
VolDown.Font = Enum.Font.Gotham
VolDown.TextSize = 16
VolDown.Parent = PageMusic
Instance.new("UICorner", VolDown).CornerRadius = UDim.new(0, 8)

PlayBtn.MouseButton1Click:Connect(function()
	if currentSound then currentSound:Stop() currentSound:Destroy() currentSound = nil end
	local id = tonumber(MusicBox.Text)
	if not id then return end
	local s = Instance.new("Sound")
	s.SoundId = "rbxassetid://"..tostring(id)
	s.Volume = musicVolume
	s.Looped = true
	s.Parent = SoundService
	s:Play()
	currentSound = s
end)

StopBtn.MouseButton1Click:Connect(function()
	if currentSound then currentSound:Stop() currentSound:Destroy() currentSound = nil end
end)

VolUp.MouseButton1Click:Connect(function()
	musicVolume = math.clamp(musicVolume + 0.1, 0, 1)
	if currentSound then currentSound.Volume = musicVolume end
	VolLabel.Text = ("Volume: %.1f"):format(musicVolume)
end)

VolDown.MouseButton1Click:Connect(function()
	musicVolume = math.clamp(musicVolume - 0.1, 0, 1)
	if currentSound then currentSound.Volume = musicVolume end
	VolLabel.Text = ("Volume: %.1f"):format(musicVolume)
end)

---------------------------------------------------------------------
-- OTHERS (PageOthers): FPS GUI + Shader + Color Pickers
---------------------------------------------------------------------

-- FPS GUI (nền trắng, chữ đen)
local FpsFrame = Instance.new("Frame")
FpsFrame.Size = UDim2.new(0, 160, 0, 50)
FpsFrame.Position = UDim2.new(1, -170, 0, 10)
FpsFrame.BackgroundColor3 = Color3.fromRGB(255,255,255)
FpsFrame.Active = true
FpsFrame.Draggable = true
FpsFrame.Visible = false
FpsFrame.Parent = ScreenGui
Instance.new("UICorner", FpsFrame).CornerRadius = UDim.new(0, 8)

local FpsLabel = Instance.new("TextLabel")
FpsLabel.Size = UDim2.new(1, 0, 1, 0)
FpsLabel.BackgroundTransparency = 1
FpsLabel.Text = "FPS: 60"
FpsLabel.TextColor3 = Color3.fromRGB(0,0,0)
FpsLabel.Font = Enum.Font.GothamBold
FpsLabel.TextSize = 16
FpsLabel.Parent = FpsFrame

local FpsMinBtn = Instance.new("TextButton")
FpsMinBtn.Size = UDim2.new(0, 30, 0, 30)
FpsMinBtn.Position = UDim2.new(1, -35, 0, 5)
FpsMinBtn.Text = "-"
FpsMinBtn.Font = Enum.Font.GothamBold
FpsMinBtn.TextSize = 18
FpsMinBtn.TextColor3 = Color3.fromRGB(0,0,0)
FpsMinBtn.BackgroundColor3 = Color3.fromRGB(230,230,230)
FpsMinBtn.Parent = FpsFrame
Instance.new("UICorner", FpsMinBtn).CornerRadius = UDim.new(1,0)

FpsMinBtn.MouseButton1Click:Connect(function()
	FpsFrame.Visible = false
end)

-- FPS Update
do
	local lastUpdate = tick()
	local frames = 0
	RS.RenderStepped:Connect(function()
		frames += 1
		if tick() - lastUpdate >= 1 then
			FpsLabel.Text = "FPS: " .. tostring(frames)
			frames = 0
			lastUpdate = tick()
		end
	end)
end

-- Toggle FPS
local FpsToggleBtn = Instance.new("TextButton")
FpsToggleBtn.Size = UDim2.new(1, -10, 0, 36)
FpsToggleBtn.Text = "🎮 Toggle FPS GUI"
FpsToggleBtn.Font = Enum.Font.Gotham
FpsToggleBtn.TextSize = 16
FpsToggleBtn.BackgroundColor3 = Color3.fromRGB(230,230,230)
FpsToggleBtn.TextColor3 = Color3.fromRGB(0,0,0)
FpsToggleBtn.Parent = PageOthers
Instance.new("UICorner", FpsToggleBtn).CornerRadius = UDim.new(0, 8)

FpsToggleBtn.MouseButton1Click:Connect(function()
	FpsFrame.Visible = not FpsFrame.Visible
end)

-- Shader (mùa thu)
local ShaderBtn = Instance.new("TextButton")
ShaderBtn.Size = UDim2.new(1, -10, 0, 36)
ShaderBtn.Text = "🍂 Toggle Autumn Shader"
ShaderBtn.Font = Enum.Font.Gotham
ShaderBtn.TextSize = 16
ShaderBtn.BackgroundColor3 = Color3.fromRGB(230,230,230)
ShaderBtn.TextColor3 = Color3.fromRGB(0,0,0)
ShaderBtn.Parent = PageOthers
Instance.new("UICorner", ShaderBtn).CornerRadius = UDim.new(0, 8)

local shaderOn = false
ShaderBtn.MouseButton1Click:Connect(function()
	shaderOn = not shaderOn
	if shaderOn then
		if not game.Lighting:FindFirstChildOfClass("ColorCorrectionEffect") then
			local cc = Instance.new("ColorCorrectionEffect")
			cc.Name = "DuckHubAutumn"
			cc.Parent = game.Lighting
			cc.TintColor = Color3.fromRGB(255,200,150)
		else
			game.Lighting:FindFirstChildOfClass("ColorCorrectionEffect").TintColor = Color3.fromRGB(255,200,150)
		end
	else
		local cc = game.Lighting:FindFirstChildOfClass("ColorCorrectionEffect")
		if cc then cc.TintColor = Color3.fromRGB(255,255,255) end
	end
end)

-- Color pickers
local colors = {
	Color3.fromRGB(0,170,255), Color3.fromRGB(0,255,0),
	Color3.fromRGB(255,255,0), Color3.fromRGB(255,0,0),
	Color3.fromRGB(128,0,128), Color3.fromRGB(255,105,180),
	Color3.fromRGB(255,165,0), Color3.fromRGB(0,0,0),
	Color3.fromRGB(255,255,255)
}

local function mkColorRow(titleText)
	local holder = Instance.new("Frame")
	holder.Size = UDim2.new(1, -10, 0, 20)
	holder.BackgroundTransparency = 1
	holder.Parent = PageOthers

	local t = Instance.new("TextLabel")
	t.Size = UDim2.new(1, 0, 1, 0)
	t.BackgroundTransparency = 1
	t.Text = titleText
	t.Font = Enum.Font.GothamBold
	t.TextSize = 14
	t.TextXAlignment = Enum.TextXAlignment.Left
	t.TextColor3 = Color3.fromRGB(0,0,0)
	t.Parent = holder

	local gridFrame = Instance.new("Frame")
	gridFrame.Size = UDim2.new(1, -10, 0, 80)
	gridFrame.BackgroundTransparency = 1
	gridFrame.Parent = PageOthers

	local grid = Instance.new("UIGridLayout", gridFrame)
	grid.CellSize = UDim2.new(0, 60, 0, 24)
	grid.CellPadding = UDim2.new(0, 6, 0, 6)

	return gridFrame
end

-- Picker cho Main GUI
do
	local g = mkColorRow("🎨 Màu Main GUI:")
	for _,clr in ipairs(colors) do
		local b = Instance.new("TextButton")
		b.Text = ""
		b.BackgroundColor3 = clr
		b.Parent = g
		Instance.new("UICorner", b).CornerRadius = UDim.new(1,0)
		b.MouseButton1Click:Connect(function()
			MainFrame.BackgroundColor3 = clr
		end)
	end
end

-- Picker cho Logo
do
	local g = mkColorRow("🎨 Màu Logo:")
	for _,clr in ipairs(colors) do
		local b = Instance.new("TextButton")
		b.Text = ""
		b.BackgroundColor3 = clr
		b.Parent = g
		Instance.new("UICorner", b).CornerRadius = UDim.new(1,0)
		b.MouseButton1Click:Connect(function()
			Logo.BackgroundColor3 = clr
			-- nếu chọn đen, tự đổi chữ trắng cho dễ nhìn
			if (clr.R*255 < 40 and clr.G*255 < 40 and clr.B*255 < 40) then
				Logo.TextColor3 = Color3.fromRGB(255,255,255)
			else
				Logo.TextColor3 = Color3.fromRGB(0,0,0)
			end
		end)
	end
end
