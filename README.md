local plr=game.Players.LocalPlayer
local cam=workspace.CurrentCamera

pcall(function()
	game.CoreGui.FnafCamSystem:Destroy()
end)

local gui=Instance.new("ScreenGui")
gui.Name="Camera GUI"
gui.Parent=game.CoreGui

local frame=Instance.new("Frame")
frame.Parent=gui
frame.Size=UDim2.new(0,370,0,460)
frame.Position=UDim2.new(0.04,0,0.16,0)
frame.BackgroundColor3=Color3.fromRGB(10,10,10)
frame.Active=true
frame.Draggable=true

Instance.new("UICorner",frame).CornerRadius=UDim.new(0,14)

local stroke=Instance.new("UIStroke",frame)
stroke.Thickness=3
stroke.Color=Color3.fromRGB(170,0,255)

local title=Instance.new("TextLabel")
title.Parent=frame
title.Size=UDim2.new(0.6,0,0,38)
title.Position=UDim2.new(0.03,0,0,0)
title.BackgroundTransparency=1
title.Text="FNAF Camera System"
title.TextColor3=Color3.new(1,1,1)
title.Font=Enum.Font.GothamBlack
title.TextScaled=true

local function topBtn(txt,x)
	local b=Instance.new("TextButton")
	b.Parent=frame
	b.Size=UDim2.new(0,28,0,28)
	b.Position=UDim2.new(x,0,0.02,0)
	b.BackgroundColor3=Color3.fromRGB(20,20,20)
	b.Text=txt
	b.TextColor3=Color3.new(1,1,1)
	b.Font=Enum.Font.GothamBlack
	b.TextScaled=true

	Instance.new("UICorner",b).CornerRadius=UDim.new(0,8)

	local s=Instance.new("UIStroke",b)
	s.Color=Color3.fromRGB(170,0,255)
	s.Thickness=2

	return b
end

local mini=topBtn("-",0.78)
local close=topBtn("X",0.89)

local content=Instance.new("Frame")
content.Parent=frame
content.Size=UDim2.new(1,0,0.88,0)
content.Position=UDim2.new(0,0,0.12,0)
content.BackgroundTransparency=1

local info=Instance.new("TextLabel")
info.Parent=content
info.Size=UDim2.new(0.9,0,0,30)
info.Position=UDim2.new(0.05,0,0.01,0)
info.BackgroundTransparency=1
info.Text="Place and View Cameras"
info.TextColor3=Color3.new(1,1,1)
info.Font=Enum.Font.GothamBold
info.TextScaled=true

local cams={}
local currentView=nil
local viewing=false

local overlay=Instance.new("Frame")
overlay.Parent=gui
overlay.Size=UDim2.new(1,0,1,0)
overlay.BackgroundColor3=Color3.new(0,0,0)
overlay.BackgroundTransparency=0.82
overlay.Visible=false
overlay.ZIndex=50

local static=Instance.new("TextLabel")
static.Parent=overlay
static.Size=UDim2.new(1,0,1,0)
static.BackgroundTransparency=1
static.Text="▓▒░▓▒░▓▒░"
static.TextColor3=Color3.fromRGB(180,180,180)
static.Font=Enum.Font.Code
static.TextScaled=true
static.TextTransparency=0.8
static.Rotation=-1
static.ZIndex=51

task.spawn(function()
	while overlay.Parent do
		static.Position=UDim2.new(math.random(-1,1)/100,0,math.random(-1,1)/100,0)
		wait(0.05)
	end
end)

local function stopViewing()
	viewing=false
	currentView=nil
	overlay.Visible=false
	cam.CameraType=Enum.CameraType.Custom

	if plr.Character and plr.Character:FindFirstChild("Humanoid") then
		cam.CameraSubject=plr.Character.Humanoid
	end
end

local function refreshButtons()

	for _,v in pairs(content:GetChildren()) do
		if v:IsA("TextButton") and v.Name=="CamBtn" then
			v:Destroy()
		end
	end

	for i=1,6 do

		local b=Instance.new("TextButton")
		b.Name="CamBtn"
		b.Parent=content
		b.Size=UDim2.new(0.82,0,0,38)
		b.Position=UDim2.new(0.09,0,0.12+((i-1)*0.1),0)
		b.BackgroundColor3=Color3.fromRGB(22,22,22)

		if cams[i] then
			b.Text="VIEW CAMERA "..i
		else
			b.Text="PLACE CAMERA "..i
		end

		b.TextColor3=Color3.new(1,1,1)
		b.Font=Enum.Font.GothamBlack
		b.TextScaled=true

		Instance.new("UICorner",b).CornerRadius=UDim.new(0,10)

		local s=Instance.new("UIStroke",b)
		s.Color=Color3.fromRGB(170,0,255)
		s.Thickness=2

		b.MouseButton1Click:Connect(function()

			local root=plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")

			if not cams[i] then

				if root then

					local p=Instance.new("Part")
					p.Anchored=true
					p.CanCollide=false
					p.Size=Vector3.new(1,1,1)
					p.Shape=Enum.PartType.Ball
					p.Material=Enum.Material.Neon
					p.Color=Color3.fromRGB(170,0,255)
					p.Position=root.Position+Vector3.new(0,2,0)
					p.Name="Cam"..i
					p.Parent=workspace

					cams[i]=p

					info.Text="Camera "..i.." placed"

					refreshButtons()
				end

			else

				viewing=true
				currentView=i

				overlay.Visible=true

				cam.CameraType=Enum.CameraType.Scriptable
				cam.CFrame=cams[i].CFrame

				info.Text="Viewing Camera "..i
			end
		end)
	end
end

refreshButtons()

local stop=Instance.new("TextButton")
stop.Parent=content
stop.Size=UDim2.new(0.39,0,0,35)
stop.Position=UDim2.new(0.09,0,0.75,0)
stop.BackgroundColor3=Color3.fromRGB(20,20,20)
stop.Text="STOP VIEW"
stop.TextColor3=Color3.new(1,1,1)
stop.Font=Enum.Font.GothamBlack
stop.TextScaled=true

Instance.new("UICorner",stop).CornerRadius=UDim.new(0,10)

local stopStroke=Instance.new("UIStroke",stop)
stopStroke.Color=Color3.fromRGB(170,0,255)
stopStroke.Thickness=2

stop.MouseButton1Click:Connect(function()
	stopViewing()
	info.Text="View stopped"
end)

local clearCurrent=Instance.new("TextButton")
clearCurrent.Parent=content
clearCurrent.Size=UDim2.new(0.39,0,0,35)
clearCurrent.Position=UDim2.new(0.52,0,0.75,0)
clearCurrent.BackgroundColor3=Color3.fromRGB(20,20,20)
clearCurrent.Text="CLEAR VIEWED"
clearCurrent.TextColor3=Color3.new(1,1,1)
clearCurrent.Font=Enum.Font.GothamBlack
clearCurrent.TextScaled=true

Instance.new("UICorner",clearCurrent).CornerRadius=UDim.new(0,10)

local ccStroke=Instance.new("UIStroke",clearCurrent)
ccStroke.Color=Color3.fromRGB(170,0,255)
ccStroke.Thickness=2

clearCurrent.MouseButton1Click:Connect(function()

	if currentView and cams[currentView] then

		cams[currentView]:Destroy()
		cams[currentView]=nil

		stopViewing()

		refreshButtons()

		info.Text="Cleared Camera "..currentView
	end
end)

local clearAll=Instance.new("TextButton")
clearAll.Parent=content
clearAll.Size=UDim2.new(0.82,0,0,35)
clearAll.Position=UDim2.new(0.09,0,0.86,0)
clearAll.BackgroundColor3=Color3.fromRGB(20,20,20)
clearAll.Text="CLEAR ALL CAMERAS"
clearAll.TextColor3=Color3.new(1,1,1)
clearAll.Font=Enum.Font.GothamBlack
clearAll.TextScaled=true

Instance.new("UICorner",clearAll).CornerRadius=UDim.new(0,10)

local caStroke=Instance.new("UIStroke",clearAll)
caStroke.Color=Color3.fromRGB(170,0,255)
caStroke.Thickness=2

clearAll.MouseButton1Click:Connect(function()

	for i,v in pairs(cams) do
		if v then
			v:Destroy()
		end
	end

	cams={}

	stopViewing()

	refreshButtons()

	info.Text="All cameras cleared"
end)

mini.MouseButton1Click:Connect(function()

	content.Visible=not content.Visible

	if content.Visible then
		frame.Size=UDim2.new(0,370,0,460)
	else
		frame.Size=UDim2.new(0,370,0,42)
	end
end)

close.MouseButton1Click:Connect(function()

	stopViewing()

	for _,v in pairs(cams) do
		if v then
			v:Destroy()
		end
	end

	gui:Destroy()
end)
