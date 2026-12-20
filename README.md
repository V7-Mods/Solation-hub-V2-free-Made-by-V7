local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local Stats = game:GetService("Stats")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local guiParent = player:WaitForChild("PlayerGui")

local gui = Instance.new("ScreenGui")
gui.Name = "SolationHubV2"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.Parent = guiParent

local accent = Color3.fromRGB(0,170,255)
local dark = Color3.fromRGB(17,18,25)
local panel = Color3.fromRGB(25,26,35)
local buttonColor = Color3.fromRGB(38,40,51)

local buttonOpacity = 0.08
local sidebarOpacity = 0.08
local topbarOpacity = 0.05

local enabled = {}
local defaultSpeed = 16
local walkSpeed = 16
local flySpeed = 65
local flying = false
local menuClosed = false

local originalGravity = workspace.Gravity
local originalFOV = workspace.CurrentCamera.FieldOfView
local originalBrightness = Lighting.Brightness
local originalFogEnd = Lighting.FogEnd

local function round(object, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0,radius)
    corner.Parent = object
    return corner
end

local function stroke(object, color, thickness)
    local s = Instance.new("UIStroke")
    s.Color = color
    s.Thickness = thickness or 1
    s.Parent = object
    return s
end

local function make(class,parent,properties)
    local object = Instance.new(class)
    for key,value in pairs(properties or {}) do
        object[key] = value
    end
    object.Parent = parent
    return object
end

local function humanoid()
    local character = player.Character
    return character and character:FindFirstChildOfClass("Humanoid")
end

local function root()
    local character = player.Character
    return character and character:FindFirstChild("HumanoidRootPart")
end

-- MAIN WINDOW

local main = make("Frame",gui,{
    Name = "Main",
    Size = UDim2.fromOffset(650,440),
    Position = UDim2.new(0.5,-325,0.5,-220),
    BackgroundColor3 = dark,
    BorderSizePixel = 0,
    ClipsDescendants = true
})

round(main,22)
local mainStroke = stroke(main,accent,2)

-- TOP BAR

local top = make("Frame",main,{
    Size = UDim2.new(1,0,0,48),
    BackgroundColor3 = Color3.fromRGB(27,29,39),
    BackgroundTransparency = topbarOpacity,
    BorderSizePixel = 0
})
round(top,22)

make("TextLabel",top,{
    Text = "SOLATION HUB V2",
    Position = UDim2.fromOffset(17,0),
    Size = UDim2.new(0.7,0,1,0),
    BackgroundTransparency = 1,
    TextColor3 = accent,
    Font = Enum.Font.GothamBold,
    TextSize = 19,
    TextXAlignment = Enum.TextXAlignment.Left
})

local minimize = make("TextButton",top,{
    Text = "−",
    Position = UDim2.new(1,-76,0,8),
    Size = UDim2.fromOffset(30,30),
    BackgroundColor3 = buttonColor,
    TextColor3 = Color3.new(1,1,1),
    Font = Enum.Font.GothamBold,
    TextSize = 22,
    BorderSizePixel = 0
})
round(minimize,12)

local close = make("TextButton",top,{
    Text = "×",
    Position = UDim2.new(1,-39,0,8),
    Size = UDim2.fromOffset(30,30),
    BackgroundColor3 = Color3.fromRGB(150,40,50),
    TextColor3 = Color3.new(1,1,1),
    Font = Enum.Font.GothamBold,
    TextSize = 20,
    BorderSizePixel = 0
})
round(close,12)

-- DRAG MAIN WINDOW

local dragging = false
local dragStart
local startPosition

top.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position-dragStart
        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset+delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset+delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- S BUTTON

local reopen = make("TextButton",gui,{
    Name = "ReopenButton",
    Text = "S",
    Size = UDim2.fromOffset(50,46),
    Position = UDim2.new(0.5,-25,0,12),
    BackgroundColor3 = dark,
    TextColor3 = accent,
    Font = Enum.Font.GothamBold,
    TextSize = 25,
    Visible = false,
    BorderSizePixel = 0
})

round(reopen,13)
local reopenStroke = stroke(reopen,accent,2)

-- DRAGGABLE S BUTTON

local sDragging = false
local sMoved = false
local sStart
local sPosition

reopen.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        sDragging = true
        sMoved = false
        sStart = input.Position
        sPosition = reopen.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if sDragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position-sStart

        if delta.Magnitude > 4 then
            sMoved = true
        end

        reopen.Position = UDim2.new(
            sPosition.X.Scale,
            sPosition.X.Offset+delta.X,
            sPosition.Y.Scale,
            sPosition.Y.Offset+delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        sDragging = false
    end
end)

minimize.MouseButton1Click:Connect(function()
    main.Visible = false
    reopen.Visible = true
end)

reopen.MouseButton1Click:Connect(function()
    if not sMoved and not menuClosed then
        main.Visible = true
        reopen.Visible = false
    end
end)

close.MouseButton1Click:Connect(function()
    menuClosed = true
    gui:Destroy()
end)

-- SIDEBAR

local sidebar = make("Frame",main,{
    Position = UDim2.fromOffset(0,48),
    Size = UDim2.new(0,155,1,-48),
    BackgroundColor3 = Color3.fromRGB(21,22,30),
    BackgroundTransparency = sidebarOpacity,
    BorderSizePixel = 0
})
round(sidebar,22)

local tabs = {
    "Movement",
    "Overpowered",
    "Player",
    "Visuals",
    "Exploits",
    "Fun",
    "Misc",
    "Credits",
    "Settings"
}

local content = make("ScrollingFrame",main,{
    Position = UDim2.fromOffset(165,58),
    Size = UDim2.new(1,-175,1,-68),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 4,
    ScrollBarImageColor3 = accent,
    CanvasSize = UDim2.new()
})

local layout = make("UIListLayout",content,{
    Padding = UDim.new(0,8),
    SortOrder = Enum.SortOrder.LayoutOrder
})

layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    content.CanvasSize = UDim2.new(
        0,0,0,layout.AbsoluteContentSize.Y+15
    )
end)

local function clearContent()
    for _,item in ipairs(content:GetChildren()) do
        if item:IsA("GuiObject") and item ~= layout then
            item:Destroy()
        end
    end
end

local function addLabel(text)
    make("TextLabel",content,{
        Text = text,
        Size = UDim2.new(1,-10,0,30),
        BackgroundTransparency = 1,
        TextColor3 = accent,
        Font = Enum.Font.GothamBold,
        TextSize = 16,
        TextXAlignment = Enum.TextXAlignment.Left
    })
end

-- REGULAR BUTTON

local function addButton(text,callback)
    local b = make("TextButton",content,{
        Text = text,
        Size = UDim2.new(1,-10,0,36),
        BackgroundColor3 = buttonColor,
        BackgroundTransparency = buttonOpacity,
        TextColor3 = Color3.new(1,1,1),
        Font = Enum.Font.Gotham,
        TextSize = 13,
        BorderSizePixel = 0
    })

    round(b,11)

    b.MouseButton1Click:Connect(callback)
    return b
end

-- SLIDING BALL SWITCH

local function addToggle(name,callback)
    enabled[name] = enabled[name] or false

    local row = make("Frame",content,{
        Size = UDim2.new(1,-10,0,43),
        BackgroundColor3 = buttonColor,
        BackgroundTransparency = buttonOpacity,
        BorderSizePixel = 0
    })

    round(row,11)

    make("TextLabel",row,{
        Text = name,
        Position = UDim2.fromOffset(12,0),
        Size = UDim2.new(1,-85,1,0),
        BackgroundTransparency = 1,
        TextColor3 = Color3.new(1,1,1),
        Font = Enum.Font.Gotham,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left
    })

    local track = make("TextButton",row,{
        Text = "",
        Size = UDim2.fromOffset(48,26),
        Position = UDim2.new(1,-60,0.5,-13),
        BackgroundColor3 = Color3.fromRGB(65,65,75),
        BorderSizePixel = 0,
        AutoButtonColor = false
    })

    round(track,20)

    local ball = make("Frame",track,{
        Size = UDim2.fromOffset(20,20),
        Position = UDim2.fromOffset(3,3),
        BackgroundColor3 = Color3.new(1,1,1),
        BorderSizePixel = 0
    })

    round(ball,20)

    local function update(animate)
        local isOn = enabled[name]
        local targetPosition

        if isOn then
            targetPosition = UDim2.fromOffset(25,3)
        else
            targetPosition = UDim2.fromOffset(3,3)
        end

        local targetColor = isOn
            and accent
            or Color3.fromRGB(65,65,75)

        if animate then
            TweenService:Create(
                ball,
                TweenInfo.new(0.18,Enum.EasingStyle.Quad),
                {Position = targetPosition}
            ):Play()

            TweenService:Create(
                track,
                TweenInfo.new(0.18,Enum.EasingStyle.Quad),
                {BackgroundColor3 = targetColor}
            ):Play()
        else
            ball.Position = targetPosition
            track.BackgroundColor3 = targetColor
        end
    end

    local function toggle()
        enabled[name] = not enabled[name]
        update(true)

        if callback then
            callback(enabled[name])
        end
    end

    track.MouseButton1Click:Connect(toggle)

    row.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            local position = input.Position
            local trackPosition = track.AbsolutePosition
            local trackSize = track.AbsoluteSize

            if position.X < trackPosition.X
            or position.X > trackPosition.X+trackSize.X then
                toggle()
            end
        end
    end)

    update(false)
    return row
end

-- SLIDER

local function addSlider(name,min,max,default,callback)
    local holder = make("Frame",content,{
        Size = UDim2.new(1,-10,0,58),
        BackgroundColor3 = buttonColor,
        BorderSizePixel = 0
    })

    round(holder,11)

    local label = make("TextLabel",holder,{
        Text = name..": "..default,
        Position = UDim2.fromOffset(10,2),
        Size = UDim2.new(1,-20,0,25),
        BackgroundTransparency = 1,
        TextColor3 = Color3.new(1,1,1),
        Font = Enum.Font.Gotham,
        TextSize = 13,
        TextXAlignment = Enum.TextXAlignment.Left
    })

    local bar = make("TextButton",holder,{
        Text = "",
        Position = UDim2.fromOffset(10,37),
        Size = UDim2.new(1,-20,0,7),
        BackgroundColor3 = Color3.fromRGB(65,65,75),
        BorderSizePixel = 0
    })

    round(bar,10)

    local fill = make("Frame",bar,{
        Size = UDim2.new((default-min)/(max-min),0,1,0),
        BackgroundColor3 = accent,
        BorderSizePixel = 0
    })

    round(fill,10)

    local function update(x)
        local ratio = math.clamp(
            (x-bar.AbsolutePosition.X)/bar.AbsoluteSize.X,
            0,1
        )

        local value = math.floor(min+(max-min)*ratio)
        fill.Size = UDim2.new(ratio,0,1,0)
        label.Text = name..": "..value
        callback(value)
    end

    bar.MouseButton1Down:Connect(function()
        update(UIS:GetMouseLocation().X)

        local move
        local ended

        move = UIS.InputChanged:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseMovement then
                update(input.Position.X)
            end
        end)

        ended = UIS.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                move:Disconnect()
                ended:Disconnect()
            end
        end)
    end)
end

-- ORIGINAL MOD LISTS

local movementMods = {
    "Sprint", "Super Sprint", "Jump Boost", "Super Jump",
    "Low Gravity", "High Gravity", "Floaty Movement",
    "High Hip Height", "Fast Rotation", "Slow Rotation",
    "Auto Rotate", "Camera FOV Boost", "Extra FOV",
    "Infinite Jump", "Air Jump", "Air Control", "Fast Climb",
    "Quick Recovery", "Long Jump", "Mega Jump", "Smooth Movement",
    "Speed Boost", "Ultra Speed", "Jump Control", "No Camera Shake"
}

local overpoweredMods = {
    "Double Speed", "Triple Speed", "Mega Speed", "Jump Power Plus",
    "Super Jump Power", "Low Gravity Plus", "High Gravity Plus",
    "Mega FOV", "Wide Camera", "Night Vision", "Full Bright",
    "Color Boost", "Bloom Vision", "No Fog", "Camera Zoom Plus",
    "Camera Zoom Max", "Fast Rotation Plus", "High Hip Plus",
    "Float Mode", "Smooth Camera", "Extra Jump", "Air Jump Plus",
    "Long Jump Plus", "Quick Movement", "Ultra Movement",
    "Enhanced Lighting", "Rainbow Vision", "Bright Vision",
    "Wide View", "Super Camera"
}

-- VISUAL EFFECTS

local colorEffect = Instance.new("ColorCorrectionEffect")
colorEffect.Name = "SolationColorEffect"
colorEffect.Enabled = false
colorEffect.Parent = Lighting

local bloomEffect = Instance.new("BloomEffect")
bloomEffect.Name = "SolationBloom"
bloomEffect.Enabled = false
bloomEffect.Parent = Lighting

local function applyEffects()
    local h = humanoid()
    if not h then return end

    local speed = walkSpeed

    if enabled["Sprint"] then speed = 24 end
    if enabled["Super Sprint"] then speed = 32 end
    if enabled["Speed Boost"] then speed = 40 end
    if enabled["Ultra Speed"] then speed = 60 end
    if enabled["Double Speed"] then speed = walkSpeed*2 end
    if enabled["Triple Speed"] then speed = walkSpeed*3 end
    if enabled["Mega Speed"] then speed = walkSpeed*4 end
    if enabled["Quick Movement"] then speed = math.max(speed,45) end
    if enabled["Ultra Movement"] then speed = math.max(speed,70) end
    if enabled["Fast Climb"] then speed = math.max(speed,26) end
    if enabled["Quick Movement"] then speed = math.max(speed,45) end
    if enabled["Smooth Movement"] then speed = math.max(speed,20) end
    if enabled["Air Control"] then speed = math.max(speed,24) end

    h.WalkSpeed = speed

    local jump = 50

    if enabled["Jump Control"] then jump = 60 end
    if enabled["Jump Boost"] then jump = 75 end
    if enabled["Long Jump"] then jump = 85 end
    if enabled["Long Jump Plus"] then jump = 105 end
    if enabled["Super Jump"] or enabled["Mega Jump"] then
        jump = 110
    end
    if enabled["Jump Power Plus"] then jump = 130 end
    if enabled["Super Jump Power"] then jump = 160 end

    h.UseJumpPower = true
    h.JumpPower = jump

    -- Rotation toggles share one Humanoid property; Slow Rotation takes priority.
    if enabled["Slow Rotation"] then
        h.AutoRotate = false
    elseif enabled["Fast Rotation"] or enabled["Fast Rotation Plus"] then
        h.AutoRotate = true
    elseif enabled["Auto Rotate"] ~= nil then
        h.AutoRotate = enabled["Auto Rotate"]
    else
        h.AutoRotate = true
    end

    if enabled["High Hip Height"] or enabled["High Hip Plus"] then
        h.HipHeight = 5
    else
        h.HipHeight = 0
    end

    local gravity = originalGravity

    if enabled["Low Gravity"] or enabled["Low Gravity Plus"] then
        gravity = 80
    end
    if enabled["Floaty Movement"] or enabled["Float Mode"] then
        gravity = math.min(gravity, 120)
    end
    if enabled["High Gravity"] or enabled["High Gravity Plus"] then
        gravity = 260
    end

    workspace.Gravity = gravity

    local camera = workspace.CurrentCamera

    local targetFOV = originalFOV
    if enabled["Super Camera"] then
        targetFOV = 120
    elseif enabled["Smooth Camera"] then
        targetFOV = 90
    elseif enabled["Mega FOV"] then
        targetFOV = 115
    elseif enabled["Camera FOV Boost"] or enabled["Wide Camera"] or enabled["Wide View"] then
        targetFOV = 105
    elseif enabled["Extra FOV"] then
        targetFOV = 100
    end
    TweenService:Create(camera, TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        FieldOfView = targetFOV
    }):Play()

    if enabled["Camera Zoom Max"] then
        player.CameraMaxZoomDistance = 100
        player.CameraMinZoomDistance = 0.5
    elseif enabled["Camera Zoom Plus"] then
        player.CameraMaxZoomDistance = 40
        player.CameraMinZoomDistance = 0.5
    else
        player.CameraMaxZoomDistance = 128
        player.CameraMinZoomDistance = 0.5
    end

    if enabled["Full Bright"] or enabled["Night Vision"]
    or enabled["Enhanced Lighting"] or enabled["Bright Vision"] then
        Lighting.Brightness = 3
    else
        Lighting.Brightness = originalBrightness
    end

    if enabled["No Fog"] then
        Lighting.FogEnd = 100000
    else
        Lighting.FogEnd = originalFogEnd
    end

    colorEffect.Enabled =
        enabled["Color Boost"] or enabled["Rainbow Vision"]

    colorEffect.Saturation =
        enabled["Rainbow Vision"] and 1 or (enabled["Color Boost"] and 0.7 or 0)
    colorEffect.Contrast = enabled["Bright Vision"] and 0.25 or 0
    colorEffect.TintColor = enabled["Night Vision"]
        and Color3.fromRGB(190,255,190) or Color3.new(1,1,1)

    bloomEffect.Enabled =
        enabled["Bloom Vision"] or enabled["Bright Vision"]
    bloomEffect.Intensity = enabled["Bright Vision"] and 1.5 or 0.35
end

-- FLY

local bodyVelocity
local bodyGyro

local function stopFly()
    flying = false

    if bodyVelocity then
        bodyVelocity:Destroy()
        bodyVelocity = nil
    end

    if bodyGyro then
        bodyGyro:Destroy()
        bodyGyro = nil
    end
end

local function startFly()
    local r = root()
    if not r then return end

    stopFly()
    flying = true

    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(1000000,1000000,1000000)
    bodyVelocity.Velocity = Vector3.zero
    bodyVelocity.Parent = r

    bodyGyro = Instance.new("BodyGyro")
    bodyGyro.MaxTorque = Vector3.new(1000000,1000000,1000000)
    bodyGyro.P = 10000
    bodyGyro.CFrame = workspace.CurrentCamera.CFrame
    bodyGyro.Parent = r
end

RunService.RenderStepped:Connect(function()
    if not flying or not bodyVelocity or not bodyGyro then
        return
    end

    local camera = workspace.CurrentCamera
    local direction = Vector3.zero

    if UIS:IsKeyDown(Enum.KeyCode.W) then
        direction += camera.CFrame.LookVector
    end

    if UIS:IsKeyDown(Enum.KeyCode.S) then
        direction -= camera.CFrame.LookVector
    end

    if UIS:IsKeyDown(Enum.KeyCode.A) then
        direction -= camera.CFrame.RightVector
    end

    if UIS:IsKeyDown(Enum.KeyCode.D) then
        direction += camera.CFrame.RightVector
    end

    if UIS:IsKeyDown(Enum.KeyCode.Space) then
        direction += Vector3.yAxis
    end

    if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
        direction -= Vector3.yAxis
    end

    bodyVelocity.Velocity =
        direction.Magnitude > 0
        and direction.Unit*flySpeed
        or Vector3.zero

    bodyGyro.CFrame = camera.CFrame
end)

-- INFINITE JUMP

UIS.JumpRequest:Connect(function()
    if enabled["Infinite Jump"]
    or enabled["Air Jump"]
    or enabled["Extra Jump"]
    or enabled["Air Jump Plus"] then

        local h = humanoid()

        if h then
            h:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

-- TAB CONTENT

local fpsLabel, pingLabel, fpsBox, pingBox, fpsStroke, pingStroke

local function showTab(tab)
    clearContent()

    if tab == "Movement" then
        addLabel("MOVEMENT")

        addToggle("Fly",function(value)
            if value then
                startFly()
            else
                stopFly()
            end
        end)

        addSlider("Fly Speed",10,200,65,function(value)
            flySpeed = value
        end)

        addSlider("Walk Speed",16,150,16,function(value)
            walkSpeed = value
            applyEffects()
        end)

        for _,name in ipairs(movementMods) do
            addToggle(name,function(value)
                if name == "Quick Recovery" and value then
                    local h = humanoid()
                    if h then h:ChangeState(Enum.HumanoidStateType.GettingUp) end
                    enabled[name] = false
                elseif name == "No Camera Shake" then
                    -- This suppresses Humanoid.CameraOffset shakes; custom camera scripts
                    -- that directly change CurrentCamera.CFrame need their own integration.
                    local h = humanoid()
                    if h then h.CameraOffset = Vector3.zero end
                end
                applyEffects()
            end)
        end

    elseif tab == "Overpowered" then
        addLabel("OVERPOWERED")

        for _,name in ipairs(overpoweredMods) do
            addToggle(name,function()
                applyEffects()
            end)
        end

    elseif tab == "Player" then
        addLabel("PLAYER")

        addToggle("Auto Rotate",function(value)
            local h = humanoid()
            if h then
                h.AutoRotate = value
            end
        end)

        addToggle("Show Character Name",function(value)
            local h = humanoid()
            if h then
                h.DisplayDistanceType = value
                    and Enum.HumanoidDisplayDistanceType.Viewer
                    or Enum.HumanoidDisplayDistanceType.None
            end
        end)

        addButton("Reset Character",function()
            local h = humanoid()
            if h then
                h.Health = 0
            end
        end)

    elseif tab == "Visuals" then
        addLabel("VISUALS")

        for _,name in ipairs({
            "Full Bright",
            "Night Vision",
            "No Fog",
            "Color Boost",
            "Bloom Vision",
            "Rainbow Vision",
            "Bright Vision"
        }) do
            addToggle(name,function()
                applyEffects()
            end)
        end

    elseif tab == "Exploits" then
        addLabel("LOCAL EXPERIMENTAL FEATURES")

        addToggle("Infinite Jump",function() end)
        addToggle("Air Jump",function() end)
        addToggle("Extra Jump",function() end)
        addToggle("Air Jump Plus",function() end)

    elseif tab == "Fun" then
        addLabel("FUN")

        addToggle("Floaty Movement",function()
            applyEffects()
        end)

        addToggle("Camera FOV Boost",function()
            applyEffects()
        end)

        addToggle("Extra FOV",function()
            applyEffects()
        end)

        addToggle("Wide Camera",function()
            applyEffects()
        end)

    elseif tab == "Misc" then
        addLabel("MISC")

        addButton("Reset Local Settings",function()
            for name in pairs(enabled) do
                enabled[name] = false
            end
            enabled["Show FPS"] = true
            enabled["Show Ping"] = true
            if fpsBox then fpsBox.Visible = true end
            if pingBox then pingBox.Visible = true end

            walkSpeed = defaultSpeed
            stopFly()
            workspace.Gravity = originalGravity
            Lighting.Brightness = originalBrightness
            Lighting.FogEnd = originalFogEnd
            workspace.CurrentCamera.FieldOfView = originalFOV
            player.CameraMaxZoomDistance = 128
            player.CameraMinZoomDistance = 0.5
            colorEffect.Enabled = false
            bloomEffect.Enabled = false

            local h = humanoid()
            if h then
                h.WalkSpeed = defaultSpeed
                h.JumpPower = 50
                h.HipHeight = 0
                h.AutoRotate = true
            end

            showTab("Misc")
        end)

    elseif tab == "Credits" then
        addLabel("CREDITS")
        addButton("Created by v7",function() end)

    elseif tab == "Settings" then
        addLabel("MENU SETTINGS")

        addSlider("Panel Opacity",0,100,92,function(value)
            main.BackgroundTransparency = 1-value/100
        end)

        addSlider("Button Opacity",0,60,8,function(value)
            buttonOpacity = value/100
            for _,object in ipairs(content:GetChildren()) do
                if object:IsA("TextButton") or object:IsA("Frame") then
                    if object.Name ~= "UIListLayout" then
                        if object:IsA("TextButton") or object.Size.Y.Offset == 43
                        or object.Size.Y.Offset == 58 then
                            object.BackgroundTransparency = buttonOpacity
                        end
                    end
                end
            end
            for _,object in ipairs(sidebar:GetChildren()) do
                if object:IsA("TextButton") then
                    object.BackgroundTransparency = buttonOpacity
                end
            end
        end)

        addSlider("Sidebar Opacity",0,70,8,function(value)
            sidebarOpacity = value/100
            sidebar.BackgroundTransparency = sidebarOpacity
            for _,object in ipairs(sidebar:GetChildren()) do
                if object:IsA("TextButton") then
                    object.BackgroundTransparency = math.clamp(sidebarOpacity,0,0.7)
                end
            end
        end)

        addSlider("Top Bar Opacity",0,70,5,function(value)
            topbarOpacity = value/100
            top.BackgroundTransparency = topbarOpacity
        end)

        addLabel("THEME COLORS")

        local palettes = {
            Blue = Color3.fromRGB(0,170,255),
            Purple = Color3.fromRGB(170,70,255),
            Pink = Color3.fromRGB(255,60,160),
            Red = Color3.fromRGB(255,60,60),
            Green = Color3.fromRGB(50,220,120),
            Cyan = Color3.fromRGB(0,230,230),
            Orange = Color3.fromRGB(255,140,30),
            Yellow = Color3.fromRGB(255,220,40),
            White = Color3.fromRGB(245,245,245),
            Black = Color3.fromRGB(40,40,40)
        }

        for name,color in pairs(palettes) do
            addButton(name,function()
                accent = color
                mainStroke.Color = accent
                reopenStroke.Color = accent
                reopen.TextColor3 = accent
                content.ScrollBarImageColor3 = accent
                if fpsLabel then fpsLabel.TextColor3 = accent end
                if pingLabel then pingLabel.TextColor3 = accent end
                if fpsStroke then fpsStroke.Color = accent end
                if pingStroke then pingStroke.Color = accent end
                showTab("Settings")
            end)
        end

        addToggle("Show Sidebar",function(value)
            sidebar.Visible = value
        end)

        addToggle("Rainbow Theme",function(value)
            if value then
                task.spawn(function()
                    while enabled["Rainbow Theme"] and gui.Parent do
                        local hue = (os.clock()%5)/5
                        accent = Color3.fromHSV(hue,0.85,1)
                        mainStroke.Color = accent
                        reopenStroke.Color = accent
                        reopen.TextColor3 = accent
                        content.ScrollBarImageColor3 = accent
                        task.wait(0.05)
                    end
                end)
            end
        end)

        addToggle("Show FPS",function(value)
            if fpsBox then fpsBox.Visible = value end
        end)

        addToggle("Show Ping",function(value)
            if pingBox then pingBox.Visible = value end
        end)

        addSlider("Stat Box Opacity",0,100,78,function(value)
            local transparency = 1-value/100
            if fpsBox then fpsBox.BackgroundTransparency = transparency end
            if pingBox then pingBox.BackgroundTransparency = transparency end
        end)

        addSlider("UI Scale",70,130,100,function(value)
            main.Size = UDim2.fromOffset(
                650*value/100,
                440*value/100
            )
        end)

        addButton("Reset Theme",function()
            accent = Color3.fromRGB(0,170,255)
            buttonOpacity = 0.08
            sidebarOpacity = 0.08
            topbarOpacity = 0.05
            mainStroke.Color = accent
            reopenStroke.Color = accent
            reopen.TextColor3 = accent
            content.ScrollBarImageColor3 = accent
            if fpsLabel then fpsLabel.TextColor3 = accent end
            if pingLabel then pingLabel.TextColor3 = accent end
            if fpsStroke then fpsStroke.Color = accent end
            if pingStroke then pingStroke.Color = accent end
            main.BackgroundTransparency = 0.08
            sidebar.BackgroundTransparency = sidebarOpacity
            top.BackgroundTransparency = topbarOpacity

            for _,object in ipairs(content:GetChildren()) do
                if object:IsA("TextButton") or object:IsA("Frame") then
                    if object:IsA("TextButton") or object.Size.Y.Offset == 43
                    or object.Size.Y.Offset == 58 then
                        object.BackgroundTransparency = buttonOpacity
                    end
                end
            end

            showTab("Settings")
        end)
    end
end


for index,tab in ipairs(tabs) do
    local b = make("TextButton",sidebar,{
        Text = tab,
        Size = UDim2.new(1,-12,0,34),
        Position = UDim2.fromOffset(6,6+(index-1)*39),
        BackgroundColor3 = buttonColor,
        BackgroundTransparency = buttonOpacity,
        TextColor3 = Color3.new(1,1,1),
        Font = Enum.Font.Gotham,
        TextSize = 13,
        BorderSizePixel = 0
    })

    round(b,12)

    b.MouseButton1Click:Connect(function()
        showTab(tab)
    end)
end

local function makeStatBox(name, initialText, position)
    local box = make("Frame", gui, {
        Name = name .. "Box",
        Position = position,
        Size = UDim2.fromOffset(120,34),
        BackgroundColor3 = Color3.fromRGB(18,18,25),
        BackgroundTransparency = 0.22,
        BorderSizePixel = 0,
        Active = true
    })
    round(box,10)
    local outline = stroke(box, accent, 1)
    outline.Transparency = 0.2
    local label = make("TextLabel", box, {
        Name = name .. "Text",
        Text = initialText,
        Size = UDim2.fromScale(1,1),
        BackgroundTransparency = 1,
        TextColor3 = accent,
        Font = Enum.Font.GothamBold,
        TextSize = 13
    })

    local draggingBox = false
    local dragStart, boxStart
    box.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            draggingBox = true
            dragStart = input.Position
            boxStart = box.Position
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if draggingBox and (input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            box.Position = UDim2.new(
                boxStart.X.Scale, boxStart.X.Offset + delta.X,
                boxStart.Y.Scale, boxStart.Y.Offset + delta.Y
            )
        end
    end)
    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            draggingBox = false
        end
    end)
    return label, box, outline
end

enabled["Show FPS"] = true
enabled["Show Ping"] = true
enabled["Auto Rotate"] = true
fpsLabel, fpsBox, fpsStroke = makeStatBox("FPS", "FPS: --", UDim2.new(1,-135,0,12))
pingLabel, pingBox, pingStroke = makeStatBox("PING", "PING: --", UDim2.new(1,-135,0,54))

local frames = 0
local elapsed = 0
RunService.RenderStepped:Connect(function(dt)
    frames += 1
    elapsed += dt
    if elapsed >= 1 then
        fpsLabel.Text = "FPS: " .. frames
        frames = 0
        elapsed = 0
        local success, ping = pcall(function()
            return Stats.Network.ServerStatsItem["Data Ping"]:GetValueString()
        end)
        pingLabel.Text = success and ("PING: " .. tostring(ping)) or "PING: N/A"
    end
end)

RunService.RenderStepped:Connect(function()
    if enabled["Rainbow Theme"] then
        accent = Color3.fromHSV((os.clock()*0.12)%1,0.85,1)
        mainStroke.Color = accent
        reopenStroke.Color = accent
        reopen.TextColor3 = accent
        content.ScrollBarImageColor3 = accent
        fpsLabel.TextColor3 = accent
        pingLabel.TextColor3 = accent
        fpsStroke.Color = accent
        pingStroke.Color = accent
        for _, object in ipairs(sidebar:GetChildren()) do
            if object:IsA("TextButton") then object.TextColor3 = accent end
        end
    end
end)

player.CharacterAdded:Connect(function()
    stopFly()
    enabled["Fly"] = false
    task.wait(1)
    applyEffects()
end)

showTab("Movement")

print("Solation Hub V2 loaded - Created by v7")
