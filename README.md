# Veylx-scripts
These are my roblox exploit scripts I made


camera system;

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



my AUNI (artificial unintelligence);

local plr=game.Players.LocalPlayer
local UIS=game:GetService("UserInputService")

pcall(function()
	game.CoreGui.CozyAI:Destroy()
end)

local gui=Instance.new("ScreenGui")
gui.Name="CozyAI"
gui.Parent=game.CoreGui

local frame=Instance.new("Frame")
frame.Parent=gui
frame.Size=UDim2.new(0,450,0,560)
frame.Position=UDim2.new(0.3,0,0.15,0)
frame.BackgroundColor3=Color3.fromRGB(10,10,10)
frame.Active=true
frame.Draggable=true

Instance.new("UICorner",frame).CornerRadius=UDim.new(0,16)

local stroke=Instance.new("UIStroke",frame)
stroke.Thickness=3

task.spawn(function()
	while frame.Parent do
		stroke.Color=Color3.fromHSV((tick()%5)/5,1,1)
		wait(0.05)
	end
end)

local title=Instance.new("TextLabel")
title.Parent=frame
title.Size=UDim2.new(1,0,0,40)
title.BackgroundTransparency=1
title.Text="Cozy AI Massive Brain"
title.TextColor3=Color3.new(1,1,1)
title.Font=Enum.Font.GothamBlack
title.TextScaled=true

local close=Instance.new("TextButton")
close.Parent=frame
close.Size=UDim2.new(0,30,0,30)
close.Position=UDim2.new(0.92,0,0.02,0)
close.BackgroundColor3=Color3.fromRGB(30,0,40)
close.Text="X"
close.TextColor3=Color3.new(1,1,1)
close.Font=Enum.Font.GothamBlack
close.TextScaled=true

Instance.new("UICorner",close).CornerRadius=UDim.new(0,8)

local closeStroke=Instance.new("UIStroke",close)
closeStroke.Thickness=2

task.spawn(function()
	while close.Parent do
		closeStroke.Color=Color3.fromHSV((tick()%5)/5,1,1)
		wait(0.05)
	end
end)

close.MouseButton1Click:Connect(function()
	gui:Destroy()
end)

local chatBox=Instance.new("ScrollingFrame")
chatBox.Parent=frame
chatBox.Size=UDim2.new(0.92,0,0.68,0)
chatBox.Position=UDim2.new(0.04,0,0.1,0)
chatBox.BackgroundColor3=Color3.fromRGB(15,15,15)
chatBox.CanvasSize=UDim2.new(0,0,5,0)
chatBox.ScrollBarThickness=4

Instance.new("UICorner",chatBox).CornerRadius=UDim.new(0,12)

local chatStroke=Instance.new("UIStroke",chatBox)
chatStroke.Thickness=2

task.spawn(function()
	while chatBox.Parent do
		chatStroke.Color=Color3.fromHSV((tick()%5)/5,1,1)
		wait(0.05)
	end
end)

local layout=Instance.new("UIListLayout",chatBox)
layout.Padding=UDim.new(0,8)

local input=Instance.new("TextBox")
input.Parent=frame
input.Size=UDim2.new(0.7,0,0,42)
input.Position=UDim2.new(0.04,0,0.84,0)
input.BackgroundColor3=Color3.fromRGB(20,20,20)
input.PlaceholderText="Talk to Cozy AI..."
input.Text=""
input.TextColor3=Color3.new(1,1,1)
input.PlaceholderColor3=Color3.fromRGB(150,150,150)
input.Font=Enum.Font.Gotham
input.TextScaled=true

Instance.new("UICorner",input).CornerRadius=UDim.new(0,10)

local inputStroke=Instance.new("UIStroke",input)
inputStroke.Thickness=2

task.spawn(function()
	while input.Parent do
		inputStroke.Color=Color3.fromHSV((tick()%5)/5,1,1)
		wait(0.05)
	end
end)

local send=Instance.new("TextButton")
send.Parent=frame
send.Size=UDim2.new(0.2,0,0,42)
send.Position=UDim2.new(0.76,0,0.84,0)
send.BackgroundColor3=Color3.fromRGB(40,0,60)
send.Text="SEND"
send.TextColor3=Color3.new(1,1,1)
send.Font=Enum.Font.GothamBlack
send.TextScaled=true

Instance.new("UICorner",send).CornerRadius=UDim.new(0,10)

local sendStroke=Instance.new("UIStroke",send)
sendStroke.Thickness=2

task.spawn(function()
	while send.Parent do
		sendStroke.Color=Color3.fromHSV((tick()%5)/5,1,1)
		wait(0.05)
	end
end)

local function addMessage(text,isUser)

	local msg=Instance.new("TextLabel")
	msg.Parent=chatBox
	msg.Size=UDim2.new(0.92,0,0,50)
	msg.BackgroundColor3=isUser and Color3.fromRGB(40,20,60) or Color3.fromRGB(20,20,20)
	msg.TextColor3=Color3.new(1,1,1)
	msg.Font=Enum.Font.GothamBold
	msg.TextWrapped=true
	msg.TextScaled=true
	msg.AutomaticSize=Enum.AutomaticSize.Y
	msg.Text=text

	Instance.new("UICorner",msg).CornerRadius=UDim.new(0,10)

	local s=Instance.new("UIStroke",msg)
	s.Thickness=1.5

	task.spawn(function()
		while msg.Parent do
			s.Color=Color3.fromHSV((tick()%5)/5,1,1)
			wait(0.05)
		end
	end)

	task.wait()

	chatBox.CanvasSize=UDim2.new(0,0,0,layout.AbsoluteContentSize.Y+20)
	chatBox.CanvasPosition=Vector2.new(0,999999)
end

local memory={}
local lastResponses={}

local responses={

greeting={
"Yo 👋","Hey bro","Sup 😭","Hello human","Wsg","Yo what's good","Sup shadow lord ☠️"
},

angry={
"bro crashing out ☠️","anger levels rising 😭","bro entered villain arc","calm down before you punch drywall ☠️","bro woke up evil 😭"
},

sad={
"damn 😭","that sucks bro","pain.","life be frib sometimes","bro in emotional cutscene 😭","average sad arc"
},

funny={
"😭😭😭","NAHHHH ☠️","bro hilarious","that got me 😭","comedy level 100","ain't no way ☠️"
},

smart={
"Interesting 👀","Wait hold up","Lowkey makes sense","bro might actually be cooking","that's smart ngl"
},

weird={
"⍨⃝📷","caught in 4K ☠️","bro what 😭","that's suspicious","nahhh bro tweaking ☠️"
},

compliment={
"W human","bro got good taste 😭","valid honestly","respect ☠️","massive W"
},

insult={
"damn ☠️","bro woke up hateful 😭","average toxic player","villain energy detected","bro is NOT friendly ☠️"
},

music={
"music at 2AM hits different 😭","bass boosted sadness","Spotify wrapped exposing you ☠️","headphones + darkness combo"
},

food={
"food >>> everything","now im hungry 😭","peak cuisine","bro cooking ☠️"
},

sleep={
"GO TO SLEEP ☠️","2AM activities detected","sleep schedule deleted 😭"
},

school={
"homework simulator ☠️","teacher definitely yapping 😭","cafeteria food final boss"
},

youtube={
"average yt shorts comments ☠️","brainrot detected 😭","doomscrolling again"
},

movie={
"cinematic masterpiece 🎥","movie night fr","plot twist probably insane ☠️"
},

anime={
"training arc activated ☠️","main character syndrome 😭","villain speech incoming"
},

cat={
"car 🐱","tiny chaos goblin ☠️","orange cat intelligence 😭"
},

dog={
"doggo detected 🐶","woof ☠️","golden retriever energy 😭"
},

internet={
"wifi fighting demons ☠️","packet loss moment 😭","ping higher than mount everest"
},

freecam={
"cinematic drone mode 🎥","bro became a floating camera ☠️","movie director arc"
},

roblox={
"𝗥⟐𝗕𝗟◘𝗫 physics ☠️","average Roblox experience 😭","bro exploiting reality"
},

script={
"700 line spaghetti code ☠️","debugging at 4AM 😭","one missing end destroyed everything"
},

ai={
"I'm literally fake intelligence ☠️","beep boop 😭","my brain is 90% if statements"
},

rage={
"bro crashing out ☠️","controller about to evaporate 😭","wall punching arc"
},

love={
"wholesome arc 😭","rare peaceful moment ☠️","humanity restored"
},

dark={
"shadow lord environment ☠️","bro living in Gotham 😭","villain hideout vibes"
},

voice={
"batman voice detected ☠️","deep voice DLC 😭","microphone activities"
},

gaming={
"bro sweating ☠️","gaming arc activated 😭","keyboard fighting for survival"
},

frib={
"MAXIMUM FRIB DETECTED ☠️","that's frib asf 😭","advanced fribbery"
},

default={
"Interesting ☠️","Real 😭","frib","bro what","That sounds chaotic ☠️",
"understandable 😭","lowkey wild","honestly valid","wait what 😭",
"average human conversation","that's crazy ☠️","bro onto something"
}

}

local function pick(tbl)

	local filtered={}

	for _,v in pairs(tbl) do
		if v~=lastResponses[#lastResponses] and v~=lastResponses[#lastResponses-1] then
			table.insert(filtered,v)
		end
	end

	if #filtered<=0 then
		filtered=tbl
	end

	local chosen=filtered[math.random(1,#filtered)]

	table.insert(lastResponses,chosen)

	if #lastResponses>10 then
		table.remove(lastResponses,1)
	end

	return chosen
end

local function classify(msg)

	msg=string.lower(msg)

	local score={}

	for k,_ in pairs(responses) do
		score[k]=0
	end

	local function detect(words,typee,amount)
		for _,w in pairs(words) do
			if string.find(msg,w) then
				score[typee]=score[typee]+amount
			end
		end
	end

	detect({"hello","hi","hey","yo","sup"},"greeting",3)
	detect({"mad","angry","fuck","hate"},"angry",4)
	detect({"sad","cry","pain"},"sad",4)
	detect({"lol","lmao","haha","😭"},"funny",4)
	detect({"smart","code","idea"},"smart",3)
	detect({"sus","weird","freaky"},"weird",4)
	detect({"cool","awesome","fire"},"compliment",3)
	detect({"ugly","dumb","loser"},"insult",4)
	detect({"music","song","spotify"},"music",4)
	detect({"food","pizza","burger","hungry"},"food",4)
	detect({"sleep","tired","bed"},"sleep",4)
	detect({"school","teacher","homework"},"school",4)
	detect({"youtube","yt","shorts"},"youtube",4)
	detect({"movie","film"},"movie",4)
	detect({"anime","manga"},"anime",4)
	detect({"cat","kitty"},"cat",4)
	detect({"dog","puppy"},"dog",4)
	detect({"wifi","internet","lag"},"internet",4)
	detect({"freecam","camera"},"freecam",4)
	detect({"roblox","robux","executor"},"roblox",4)
	detect({"script","lua","coding"},"script",4)
	detect({"ai","chatgpt","bot"},"ai",4)
	detect({"rage","furious"},"rage",4)
	detect({"love","crush"},"love",4)
	detect({"dark","shadow"},"dark",4)
	detect({"voice","mic"},"voice",4)
	detect({"game","gaming","fps"},"gaming",4)
	detect({"frib"},"frib",10)

	local highest="default"
	local highestValue=0

	for k,v in pairs(score) do
		if v>highestValue then
			highestValue=v
			highest=k
		end
	end

	return highest
end

local function smartReply(msg)

	local lower=string.lower(msg)

	local mood=classify(msg)

	local response=pick(responses[mood])

	if memory.lastMessage then

		if string.find(lower,"same") then
			response="bro STILL talking about '"..memory.lastMessage.."' 😭"
		end

		if string.find(lower,"why") then
			response="honestly idk bro ☠️ maybe because "..memory.lastMessage
		end
	end

	if string.find(lower,"your name") then
		response="I'm Cozy AI Massive Brain 😭"
	end

	if string.find(lower,"who made you") then
		response="some shadow wizard developer probably ☠️"
	end

	if string.find(lower,"remember") then
		if memory.lastMessage then
			response="yeah 😭 you said '"..memory.lastMessage.."'"
		end
	end

	if string.find(lower,"frib") then
		response="MAXIMUM FRIB DETECTED ☠️"
	end

	if string.find(lower,"veylx") then
		response="Veylx Slider lore continues ☠️"
	end

	if string.find(lower,"steve") then
		response="Steve was never real 😭"
	end

	memory.lastMessage=msg

	return response
end

local thinking=false

local function sendMessage()

	if thinking then return end

	local text=input.Text

	if text=="" then
		return
	end

	thinking=true

	addMessage("You: "..text,true)

	input.Text=""

	wait(math.random(1,2))

	local response=smartReply(text)

	addMessage("AI: "..response,false)

	thinking=false
end

send.MouseButton1Click:Connect(sendMessage)

input.FocusLost:Connect(function(enter)
	if enter then
		sendMessage()
	end
end)

addMessage("AI: Yo 😭 I'm Cozy AI Massive Brain",false)
