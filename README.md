-- Painel Roblox: AIMBOT NORMAL/LEGIT, ESP, AIMLOCK, TEAM CHECK, FOV, HEAD/TORSO, PAINEL MÓVEL E MOSTRAR/OCULTAR
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()
local Camera = workspace.CurrentCamera
local CoreGui = game:GetService("CoreGui")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

-- GUI Painel
local ScreenGui = Instance.new("ScreenGui", CoreGui)
ScreenGui.Name = "PainelCompleto"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 300, 0, 420)
Frame.Position = UDim2.new(0, 50, 0, 50)
Frame.BackgroundColor3 = Color3.new(0.12, 0.12, 0.16)
Frame.BorderSizePixel = 0
Frame.Active = true
Frame.Draggable = true

local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "Painel Roblox Completo"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 18

local HideBtn = Instance.new("TextButton", Frame)
HideBtn.Size = UDim2.new(0, 60, 0, 25)
HideBtn.Position = UDim2.new(1, -65, 0, 5)
HideBtn.Text = "Sumir"
HideBtn.BackgroundColor3 = Color3.new(0.25, 0.25, 0.32)
HideBtn.TextColor3 = Color3.new(1, 1, 1)
HideBtn.Font = Enum.Font.SourceSans
HideBtn.TextSize = 15

local ShowPanelBtn = Instance.new("TextButton", ScreenGui)
ShowPanelBtn.Size = UDim2.new(0, 100, 0, 30)
ShowPanelBtn.Position = UDim2.new(0, 10, 0, 10)
ShowPanelBtn.Text = "Mostrar Painel"
ShowPanelBtn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.25)
ShowPanelBtn.TextColor3 = Color3.new(1, 1, 1)
ShowPanelBtn.Font = Enum.Font.SourceSans
ShowPanelBtn.TextSize = 16
ShowPanelBtn.Visible = false

HideBtn.MouseButton1Click:Connect(function()
    Frame.Visible = false
    ShowPanelBtn.Visible = true
end)

ShowPanelBtn.MouseButton1Click:Connect(function()
    Frame.Visible = true
    ShowPanelBtn.Visible = false
end)

local function CreateToggle(name, ypos)
    local btn = Instance.new("TextButton", Frame)
    btn.Size = UDim2.new(0.85, 0, 0, 28)
    btn.Position = UDim2.new(0.075, 0, 0, ypos)
    btn.Text = name .. ": OFF"
    btn.BackgroundColor3 = Color3.new(0.2, 0.2, 0.2)
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Font = Enum.Font.SourceSans
    btn.TextSize = 16
    btn.Active = true
    btn.AutoButtonColor = true
    return btn
end

local AimbotBtn = CreateToggle("Aimbot Normal", 40)
local LegitAimbotBtn = CreateToggle("Aimbot Legit", 75)
local ESPBtn = CreateToggle("ESP", 110)
local AimlockBtn = CreateToggle("Aimlock", 145)
local TeamCheckBtn = CreateToggle("TeamCheck", 180)
local FOVBtn = CreateToggle("FOV", 215)
local ShowESPBtn = CreateToggle("Mostrar ESP", 250)
local ShowFOVBtn = CreateToggle("Mostrar FOV", 285)
local AimPartBtn = CreateToggle("Mira na Cabeça", 320)

-- FOV Slider (tamanho do círculo)
local FOVSlider = Instance.new("TextBox", Frame)
FOVSlider.Size = UDim2.new(0.85, 0, 0, 30)
FOVSlider.Position = UDim2.new(0.075, 0, 0, 355)
FOVSlider.Text = "FOV: 120"
FOVSlider.BackgroundColor3 = Color3.new(0.15, 0.15, 0.22)
FOVSlider.TextColor3 = Color3.new(1, 1, 1)
FOVSlider.Font = Enum.Font.SourceSans
FOVSlider.TextSize = 16

-- Distância máxima slider
local DistanceSlider = Instance.new("TextBox", Frame)
DistanceSlider.Size = UDim2.new(0.85, 0, 0, 30)
DistanceSlider.Position = UDim2.new(0.075, 0, 0, 390)
DistanceSlider.Text = "Distância máx: 100"
DistanceSlider.BackgroundColor3 = Color3.new(0.15, 0.15, 0.22)
DistanceSlider.TextColor3 = Color3.new(1, 1, 1)
DistanceSlider.Font = Enum.Font.SourceSans
DistanceSlider.TextSize = 16

-- Variáveis principais
local aimbotEnabled, legitAimbotEnabled, espEnabled, aimlockEnabled, teamCheckEnabled = false, false, false, false, false
local fovEnabled, showESP, showFOV = false, true, true
local aimlockTarget, aimPart = nil, "Head"
local FOVRadius = 120
local MaxDistance = 100
local legitSpeed = 0.2 -- velocidade de suavização do aimbot legit

-- Alternadores
AimbotBtn.MouseButton1Click:Connect(function()
    aimbotEnabled = not aimbotEnabled
    AimbotBtn.Text = "Aimbot Normal: " .. (aimbotEnabled and "ON" or "OFF")
end)

LegitAimbotBtn.MouseButton1Click:Connect(function()
    legitAimbotEnabled = not legitAimbotEnabled
    LegitAimbotBtn.Text = "Aimbot Legit: " .. (legitAimbotEnabled and "ON" or "OFF")
end)

ESPBtn.MouseButton1Click:Connect(function()
    espEnabled = not espEnabled
    ESPBtn.Text = "ESP: " .. (espEnabled and "ON" or "OFF")
end)

AimlockBtn.MouseButton1Click:Connect(function()
    aimlockEnabled = not aimlockEnabled
    AimlockBtn.Text = "Aimlock: " .. (aimlockEnabled and "ON" or "OFF")
    if aimlockEnabled then aimlockTarget = nil end
end)

TeamCheckBtn.MouseButton1Click:Connect(function()
    teamCheckEnabled = not teamCheckEnabled
    TeamCheckBtn.Text = "TeamCheck: " .. (teamCheckEnabled and "ON" or "OFF")
end)

FOVBtn.MouseButton1Click:Connect(function()
    fovEnabled = not fovEnabled
    FOVBtn.Text = "FOV: " .. (fovEnabled and "ON" or "OFF")
end)

ShowESPBtn.MouseButton1Click:Connect(function()
    showESP = not showESP
    ShowESPBtn.Text = "Mostrar ESP: " .. (showESP and "ON" or "OFF")
end)

ShowFOVBtn.MouseButton1Click:Connect(function()
    showFOV = not showFOV
    ShowFOVBtn.Text = "Mostrar FOV: " .. (showFOV and "ON" or "OFF")
end)

AimPartBtn.MouseButton1Click:Connect(function()
    aimPart = aimPart == "Head" and "Torso" or "Head"
    AimPartBtn.Text = "Mira na " .. (aimPart == "Head" and "Cabeça" or "Torso")
end)

FOVSlider.FocusLost:Connect(function()
    local num = tonumber(FOVSlider.Text:match("%d+"))
    if num then
        FOVRadius = math.clamp(num, 20, 500)
        FOVSlider.Text = "FOV: " .. FOVRadius
    else
        FOVSlider.Text = "FOV: " .. FOVRadius
    end
end)

DistanceSlider.FocusLost:Connect(function()
    local num = tonumber(DistanceSlider.Text:match("%d+"))
    if num then
        MaxDistance = math.clamp(num, 10, 1000)
        DistanceSlider.Text = "Distância máx: " .. MaxDistance
    else
        DistanceSlider.Text = "Distância máx: " .. MaxDistance
    end
end)

-- ESP Function
function EnableESP()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local part = player.Character:FindFirstChild("Head")
            if part and not part:FindFirstChild("ESPBox") and showESP then
                local box = Instance.new("BoxHandleAdornment")
                box.Name = "ESPBox"
                box.Adornee = part
                box.Size = Vector3.new(2, 2, 2)
                box.Color3 = Color3.new(1, 0, 0)
                box.AlwaysOnTop = true
                box.ZIndex = 10
                box.Parent = part
            end
            if part and part:FindFirstChild("ESPBox") and not showESP then
                part.ESPBox:Destroy()
            end
        end
    end
end

function DisableESP()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Head") then
            for _, v in pairs(player.Character.Head:GetChildren()) do
                if v.Name == "ESPBox" then v:Destroy() end
            end
        end
    end
end

function IsEnemy(player)
    if not teamCheckEnabled then return true end
    return player.Team ~= LocalPlayer.Team
end

-- Verifica se tem parede entre o jogador local e o alvo
function IsVisible(targetPart)
    local origin = Camera.CFrame.Position
    local direction = (targetPart.Position - origin).Unit * (targetPart.Position - origin).Magnitude
    local ray = Ray.new(origin, direction)
    local hit, hitPart = workspace:FindPartOnRay(ray, LocalPlayer.Character, false, true)
    return hit and hit:IsDescendantOf(targetPart.Parent)
end

-- Get Closest Player to FOV, distância e sem parede
function GetClosestPlayer()
    local maxDist = FOVRadius
    local closest = nil
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(aimPart) and IsEnemy(player) then
            local charPart = player.Character[aimPart]
            local screenPos = Camera:WorldToViewportPoint(charPart.Position)
            local dist = (Vector2.new(screenPos.X, screenPos.Y) - Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).magnitude
            local realDist = (Camera.CFrame.Position - charPart.Position).Magnitude
            if dist < maxDist and realDist < MaxDistance and IsVisible(charPart) then
                maxDist = dist
                closest = player
            end
        end
    end
    return closest
end

-- Aimbot Normal
function AimAt(target)
    if target and target.Character and target.Character:FindFirstChild(aimPart) then
        Camera.CFrame = CFrame.new(Camera.CFrame.Position, target.Character[aimPart].Position)
    end
end

-- Aimbot Legit (suave)
function LegitAimAt(target)
    if target and target.Character and target.Character:FindFirstChild(aimPart) then
        local current = Camera.CFrame
        local goal = CFrame.new(current.Position, target.Character[aimPart].Position)
        local tween = TweenService:Create(Camera, TweenInfo.new(legitSpeed, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {CFrame = goal})
        tween:Play()
    end
end

-- FOV Circle
local FOVCircle = Instance.new("Frame", ScreenGui)
FOVCircle.BackgroundTransparency = 1
FOVCircle.BorderSizePixel = 0
FOVCircle.Size = UDim2.new(0, FOVRadius*2, 0, FOVRadius*2)
FOVCircle.Position = UDim2.new(0.5, -FOVRadius, 0.5, -FOVRadius)
FOVCircle.Name = "FOVCircle"
local uic = Instance.new("UICorner", FOVCircle)
uic.CornerRadius = UDim.new(1, 0)
local uiStroke = Instance.new("UIStroke", FOVCircle)
uiStroke.Thickness = 3
uiStroke.Color = Color3.new(1, 1, 1)

-- Main Loop
RunService.RenderStepped:Connect(function()
    if espEnabled then EnableESP() else DisableESP() end

    if fovEnabled and showFOV then
        FOVCircle.Visible = true
        FOVCircle.Size = UDim2.new(0, FOVRadius*2, 0, FOVRadius*2)
        FOVCircle.Position = UDim2.new(0.5, -FOVRadius, 0.5, -FOVRadius)
    else
        FOVCircle.Visible = false
    end

    if aimbotEnabled then
        local target = GetClosestPlayer()
        if target then
            AimAt(target)
        end
    end

    if legitAimbotEnabled then
        local target = GetClosestPlayer()
        if target then
            LegitAimAt(target)
        end
    end

    if aimlockEnabled and aimlockTarget then
        AimAt(aimlockTarget)
    end
end)

print("Painel Roblox Completo Iniciado!")
