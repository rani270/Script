-- language: Lua (Luau / Roblox Executor)
-- file: sklip_fluxo_pvp.lua
-- target: Roblox "Fluxo PvP" (cliente)
-- *UI retangular refinada com header arrastável, botão de minimizar, seções separadas
--  (Aimbot & FOV / ESP), sliders precisos e toggles modernos. Auto-Aim mira na Head.

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local UIS = game:GetService("UserInputService")
local Camera = Workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- ====================== CONFIG ======================
local CONFIG = {
    -- Aimbot & FOV
    AutoAim = true,
    AimKey = Enum.UserInputType.MouseButton2,
    UseKey = false,
    FOV = 180,
    Smoothness = 0.25,
    MaxDistance = 700,
    AimPart = "Head",
    WallCheck = false,
    IgnoreKnocked = true,
    DrawFOV = true,
    FOVColor = Color3.fromRGB(0, 255, 160),

    -- ESP
    ESP = true,
    ESPTeamCheck = true,
    ESPBox = true,
    ESPTracer = true,
    ESPChams = true,
    ESPInfo = true,
    ESPDistance = 700,
    ESPColor = Color3.fromRGB(255, 65, 65),
    ESPTextColor = Color3.fromRGB(245, 245, 250),
}

-- ====================== ESTADO ======================
local espObjects = {}
local tracerLines = {}
local fovCircle = nil
local aimingKey = false

-- ====================== HELPERS ======================
local function getChar(p) return p.Character end
local function getHead(p) local c = p.Character; return c and c:FindFirstChild("Head") end
local function getRoot(p) local c = p.Character; return c and c:FindFirstChild("HumanoidRootPart") end
local function getHum(p) local c = p.Character; return c and c:FindFirstChildOfClass("Humanoid") end

local function isAlive(p)
    local h = getHum(p)
    return h and h.Health > 0
end

local function isEnemy(p)
    if p == LocalPlayer then return false end
    if not isAlive(p) then return false end
    if CONFIG.ESPTeamCheck and p.Team and LocalPlayer.Team and p.Team == LocalPlayer.Team then
        return false
    end
    local h = getHum(p)
    if CONFIG.IgnoreKnocked and h and h:GetState() == Enum.HumanoidStateType.Physics then
        return false
    end
    return true
end

local function isVisible(part)
    if not CONFIG.WallCheck then return true end
    local camPos = Camera.CFrame.Position
    local dir = part.Position - camPos
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { LocalPlayer.Character }
    local res = Workspace:Raycast(camPos, dir, params)
    if not res then return true end
    return res.Instance:IsDescendantOf(part.Parent)
end

local function worldToScreen(pos)
    local sp, on = Camera:WorldToViewportPoint(pos)
    return on and sp.Z > 0, sp
end

-- ====================== FOV CIRCLE ======================
local function createFOVCircle()
    if not Drawing then return end
    if fovCircle then fovCircle:Remove() end
    fovCircle = Drawing.new("Circle")
    fovCircle.Thickness = 1.5
    fovCircle.Color = CONFIG.FOVColor
    fovCircle.Transparency = 0.9
    fovCircle.Filled = false
    fovCircle.Radius = CONFIG.FOV
    fovCircle.Visible = CONFIG.DrawFOV
    fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
end
createFOVCircle()

-- ====================== AIMBOT ======================
local function getClosestTarget()
    local mouse = UIS:GetMouseLocation()
    local camPos = Camera.CFrame.Position
    local best, bestDist = nil, math.huge

    for _, p in pairs(Players:GetPlayers()) do
        if not isEnemy(p) then continue end
        local part = getHead(p) or getRoot(p)
        if not part then continue end
        local on, sp = worldToScreen(part.Position)
        if not on then continue end
        local screenDist = (Vector2.new(sp.X, sp.Y) - mouse).Magnitude
        if screenDist > CONFIG.FOV then continue end
        local worldDist = (part.Position - camPos).Magnitude
        if worldDist > CONFIG.MaxDistance then continue end
        if not isVisible(part) then continue end
        if screenDist < bestDist then
            bestDist = screenDist
            best = part
        end
    end
    return best
end

local function aimAt(part)
    if not part then return end
    local camPos = Camera.CFrame.Position
    local target = CFrame.lookAt(camPos, part.Position)
    Camera.CFrame = Camera.CFrame:Lerp(target, CONFIG.Smoothness)
end

-- ====================== ESP ======================
local function createESP(p)
    local char = getChar(p)
    if not char then return nil end

    local gui = Instance.new("BillboardGui")
    gui.Name = "Sklip_ESP"
    gui.Adornee = getHead(p) or getRoot(p)
    gui.Size = UDim2.new(0, 86, 0, 116)
    gui.StudsOffset = Vector3.new(0, 2.4, 0)
    gui.AlwaysOnTop = true
    gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")

    local box = Instance.new("Frame")
    box.Name = "Box"
    box.Size = UDim2.new(1, 0, 1, 0)
    box.BackgroundTransparency = 1
    box.BorderSizePixel = 2
    box.BorderColor3 = CONFIG.ESPColor
    box.Visible = CONFIG.ESPBox
    box.Parent = gui

    local info = Instance.new("TextLabel")
    info.Name = "Info"
    info.Size = UDim2.new(1, 0, 0, 28)
    info.Position = UDim2.new(0, 0, -0.28, 0)
    info.BackgroundTransparency = 1
    info.TextColor3 = CONFIG.ESPTextColor
    info.TextStrokeTransparency = 0
    info.TextSize = 13
    info.Font = Enum.Font.GothamBold
    info.Visible = CONFIG.ESPInfo
    info.Parent = gui

    local chams
    if CONFIG.ESPChams then
        chams = Instance.new("Highlight")
        chams.Name = "Sklip_Chams"
        chams.FillColor = CONFIG.ESPColor
        chams.OutlineColor = Color3.fromRGB(255, 255, 255)
        chams.FillTransparency = 0.55
        chams.OutlineTransparency = 0
        chams.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        chams.Adornee = char
        chams.Parent = char
    end

    return { gui = gui, box = box, info = info, chams = chams }
end

local function removeESP(p)
    local e = espObjects[p]
    if e then
        if e.gui then e.gui:Destroy() end
        if e.chams then e.chams:Destroy() end
        espObjects[p] = nil
    end
    if tracerLines[p] then
        tracerLines[p]:Remove()
        tracerLines[p] = nil
    end
end

local function updateESP()
    for _, p in pairs(Players:GetPlayers()) do
        if not isEnemy(p) or not CONFIG.ESP then
            removeESP(p)
            continue
        end
        local char, head, hum = getChar(p), getHead(p), getHum(p)
        if not char or not head or not hum then
            removeESP(p)
            continue
        end
        if not espObjects[p] then
            espObjects[p] = createESP(p)
        end
        local e = espObjects[p]
        if not e then continue end

        e.gui.Adornee = head
        e.gui.Enabled = true
        e.box.Visible = CONFIG.ESPBox
        e.info.Visible = CONFIG.ESPInfo

        if e.chams then
            e.chams.Adornee = char
            e.chams.Enabled = CONFIG.ESPChams
        end

        local rootPos = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        local myPos = rootPos and rootPos.Position or Camera.CFrame.Position
        local dist = (head.Position - myPos).Magnitude
        if dist > CONFIG.ESPDistance then
            e.gui.Enabled = false
            if e.chams then e.chams.Enabled = false end
        else
            e.info.Text = string.format("%s\n[%d] %d%%", p.Name, math.floor(dist), math.floor(hum.Health / hum.MaxHealth * 100))
        end

        if CONFIG.ESPTracer and Drawing then
            local on, sp = worldToScreen(head.Position)
            local line = tracerLines[p]
            if on and e.gui.Enabled then
                if not line then
                    line = Drawing.new("Line")
                    line.Color = CONFIG.ESPColor
                    line.Thickness = 1.5
                    line.Transparency = 1
                    tracerLines[p] = line
                end
                line.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y)
                line.To = Vector2.new(sp.X, sp.Y)
                line.Visible = true
            elseif line then
                line.Visible = false
            end
        end
    end

    for p in pairs(espObjects) do
        if not Players:FindFirstChild(p.Name) then removeESP(p) end
    end
end

-- ====================== UI ======================
local function buildPanel()
    local gui = Instance.new("ScreenGui")
    gui.Name = "SklipFluxoPvP"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")

    -- Janela retangular
    local main = Instance.new("Frame")
    main.Name = "Window"
    main.Size = UDim2.new(0, 310, 0, 480)
    main.Position = UDim2.new(0.5, -155, 0.5, -240)
    main.BackgroundColor3 = Color3.fromRGB(15, 16, 21)
    main.BorderSizePixel = 0
    main.Active = true
    main.ClipsDescendants = true
    main.Parent = gui

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(50, 54, 68)
    stroke.Thickness = 1
    stroke.Parent = main

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = main

    -- Header
    local header = Instance.new("Frame")
    header.Name = "Header"
    header.Size = UDim2.new(1, 0, 0, 40)
    header.BackgroundColor3 = Color3.fromRGB(22, 24, 32)
    header.BorderSizePixel = 0
    header.Active = true
    header.Parent = main

    local headerLine = Instance.new("Frame")
    headerLine.Size = UDim2.new(1, 0, 0, 1)
    headerLine.Position = UDim2.new(0, 0, 1, -1)
    headerLine.BackgroundColor3 = Color3.fromRGB(48, 52, 66)
    headerLine.BorderSizePixel = 0
    headerLine.Parent = header

    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, -90, 1, 0)
    title.Position = UDim2.new(0, 14, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "Sklip Fluxo PvP"
    title.TextColor3 = Color3.fromRGB(240, 242, 248)
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Font = Enum.Font.GothamBold
    title.TextSize = 15
    title.Parent = header

    -- Botão minimizar
    local minBtn = Instance.new("TextButton")
    minBtn.Size = UDim2.new(0, 26, 0, 26)
    minBtn.Position = UDim2.new(1, -62, 0, 7)
    minBtn.BackgroundColor3 = Color3.fromRGB(36, 40, 52)
    minBtn.Text = "−"
    minBtn.TextColor3 = Color3.fromRGB(220, 225, 235)
    minBtn.Font = Enum.Font.GothamBold
    minBtn.TextSize = 16
    minBtn.AutoButtonColor = false
    minBtn.Parent = header
    local minCorner = Instance.new("UICorner")
    minCorner.CornerRadius = UDim.new(0, 6)
    minCorner.Parent = minBtn

    -- Botão fechar
    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.new(0, 26, 0, 26)
    closeBtn.Position = UDim2.new(1, -32, 0, 7)
    closeBtn.BackgroundColor3 = Color3.fromRGB(180, 45, 55)
    closeBtn.Text = "X"
    closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.TextSize = 13
    closeBtn.AutoButtonColor = false
    closeBtn.Parent = header
    local closeCorner = Instance.new("UICorner")
    closeCorner.CornerRadius = UDim.new(0, 6)
    closeCorner.Parent = closeBtn

    -- Corpo (scroll)
    local body = Instance.new("ScrollingFrame")
    body.Name = "Body"
    body.Size = UDim2.new(1, 0, 1, -40)
    body.Position = UDim2.new(0, 0, 0, 40)
    body.BackgroundTransparency = 1
    body.BorderSizePixel = 0
    body.ScrollBarThickness = 4
    body.ScrollBarImageColor3 = Color3.fromRGB(70, 75, 95)
    body.CanvasSize = UDim2.new(0, 0, 0, 0)
    body.AutomaticCanvasSize = Enum.AutomaticSize.Y
    body.Parent = main

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 6)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = body

    local pad = Instance.new("UIPadding")
    pad.PaddingTop = UDim.new(0, 10)
    pad.PaddingBottom = UDim.new(0, 14)
    pad.PaddingLeft = UDim.new(0, 12)
    pad.PaddingRight = UDim.new(0, 12)
    pad.Parent = body

    local order = 0
    local function nextOrder() order = order + 1; return order end

    -- Cabeçalho de seção
    local function addSection(text, color)
        local frame = Instance.new("Frame")
        frame.Size = UDim2.new(1, 0, 0, 28)
        frame.BackgroundColor3 = Color3.fromRGB(24, 27, 36)
        frame.BorderSizePixel = 0
        frame.LayoutOrder = nextOrder()
        frame.Parent = body
        local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 6); c.Parent = frame
        local accent = Instance.new("Frame")
        accent.Size = UDim2.new(0, 3, 0.6, 0)
        accent.Position = UDim2.new(0, 8, 0.2, 0)
        accent.BackgroundColor3 = color or Color3.fromRGB(0, 210, 140)
        accent.BorderSizePixel = 0
        accent.Parent = frame
        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -24, 1, 0)
        lbl.Position = UDim2.new(0, 18, 0, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = Color3.fromRGB(225, 230, 240)
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 13
        lbl.Parent = frame
        return frame
    end

    -- Toggle moderno
    local function addToggle(text, state, callback)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, 0, 0, 30)
        btn.BackgroundColor3 = Color3.fromRGB(22, 24, 31)
        btn.Text = ""
        btn.AutoButtonColor = false
        btn.LayoutOrder = nextOrder()
        btn.Parent = body
        local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 6); c.Parent = btn

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -60, 1, 0)
        lbl.Position = UDim2.new(0, 12, 0, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = Color3.fromRGB(220, 224, 234)
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Font = Enum.Font.Gotham
        lbl.TextSize = 12
        lbl.Parent = btn

        local pill = Instance.new("Frame")
        pill.Size = UDim2.new(0, 38, 0, 20)
        pill.Position = UDim2.new(1, -48, 0.5, -10)
        pill.BackgroundColor3 = state and Color3.fromRGB(0, 190, 125) or Color3.fromRGB(45, 48, 60)
        pill.BorderSizePixel = 0
        pill.Parent = btn
        local pc = Instance.new("UICorner"); pc.CornerRadius = UDim.new(1, 0); pc.Parent = pill

        local dot = Instance.new("Frame")
        dot.Size = UDim2.new(0, 14, 0, 14)
        dot.Position = state and UDim2.new(1, -16, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
        dot.BackgroundColor3 = Color3.fromRGB(250, 250, 255)
        dot.BorderSizePixel = 0
        dot.Parent = pill
        local dc = Instance.new("UICorner"); dc.CornerRadius = UDim.new(1, 0); dc.Parent = dot

        local current = state
        btn.MouseButton1Click:Connect(function()
            current = not current
            pill.BackgroundColor3 = current and Color3.fromRGB(0, 190, 125) or Color3.fromRGB(45, 48, 60)
            dot.Position = current and UDim2.new(1, -16, 0.5, -7) or UDim2.new(0, 3, 0.5, -7)
            callback(current)
        end)
        return btn
    end

    -- Slider moderno com valor
    local function addSlider(text, min, max, value, callback)
        local frame = Instance.new("Frame")
        frame.Size = UDim2.new(1, 0, 0, 42)
        frame.BackgroundColor3 = Color3.fromRGB(22, 24, 31)
        frame.BorderSizePixel = 0
        frame.LayoutOrder = nextOrder()
        frame.Parent = body
        local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 6); c.Parent = frame

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -70, 0, 18)
        lbl.Position = UDim2.new(0, 12, 0, 4)
        lbl.BackgroundTransparency = 1
        lbl.Text = text
        lbl.TextColor3 = Color3.fromRGB(220, 224, 234)
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl.Font = Enum.Font.Gotham
        lbl.TextSize = 12
        lbl.Parent = frame

        local valLbl = Instance.new("TextLabel")
        valLbl.Size = UDim2.new(0, 52, 0, 18)
        valLbl.Position = UDim2.new(1, -58, 0, 4)
        valLbl.BackgroundTransparency = 1
        valLbl.Text = tostring(value)
        valLbl.TextColor3 = Color3.fromRGB(0, 215, 145)
        valLbl.TextXAlignment = Enum.TextXAlignment.Right
        valLbl.Font = Enum.Font.GothamBold
        valLbl.TextSize = 12
        valLbl.Parent = frame

        local track = Instance.new("Frame")
        track.Size = UDim2.new(1, -24, 0, 6)
        track.Position = UDim2.new(0, 12, 0, 28)
        track.BackgroundColor3 = Color3.fromRGB(38, 42, 54)
        track.BorderSizePixel = 0
        track.Parent = frame
        local tc = Instance.new("UICorner"); tc.CornerRadius = UDim.new(1, 0); tc.Parent = track

        local fill = Instance.new("Frame")
        fill.Size = UDim2.new((value - min) / (max - min), 0, 1, 0)
        fill.BackgroundColor3 = Color3.fromRGB(0, 190, 125)
        fill.BorderSizePixel = 0
        fill.Parent = track
        local fc = Instance.new("UICorner"); fc.CornerRadius = UDim.new(1, 0); fc.Parent = fill

        local dragging = false
        local function setFromX(x)
            local rel = math.clamp((x - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
            local v = math.floor(min + rel * (max - min) + 0.5)
            fill.Size = UDim2.new(rel, 0, 1, 0)
            valLbl.Text = tostring(v)
            callback(v)
        end

        track.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                dragging = true
                setFromX(input.Position.X)
            end
        end)
        UIS.InputChanged:Connect(function(input)
            if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                setFromX(input.Position.X)
            end
        end)
        UIS.InputEnded:Connect(function(input)
            if dragging and (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) then
                dragging = false
            end
        end)
        return frame
    end

    -- ===== SEÇÃO 1: AIMBOT & FOV =====
    addSection("AIMBOT & FOV", Color3.fromRGB(0, 210, 140))
    addToggle("Auto-Aim na Cabeça", CONFIG.AutoAim, function(v) CONFIG.AutoAim = v end)
    addToggle("Mirar só com Botão Direito", CONFIG.UseKey, function(v) CONFIG.UseKey = v end)
    addToggle("Desenhar Círculo FOV", CONFIG.DrawFOV, function(v)
        CONFIG.DrawFOV = v
        if fovCircle then fovCircle.Visible = v end
    end)
    addToggle("Wall Check (visão)", CONFIG.WallCheck, function(v) CONFIG.WallCheck = v end)
    addToggle("Ignorar Deitado/Morto", CONFIG.IgnoreKnocked, function(v) CONFIG.IgnoreKnocked = v end)

    addSlider("FOV (px)", 20, 600, CONFIG.FOV, function(v)
        CONFIG.FOV = v
        if fovCircle then fovCircle.Radius = v end
    end)
    addSlider("Suavidade (%)", 5, 100, math.floor(CONFIG.Smoothness * 100), function(v)
        CONFIG.Smoothness = v / 100
    end)
    addSlider("Alcance Aim (studs)", 50, 1500, CONFIG.MaxDistance, function(v)
        CONFIG.MaxDistance = v
    end)

    -- ===== SEÇÃO 2: ESP =====
    addSection("ESP", Color3.fromRGB(255, 75, 75))
    addToggle("ESP Ativado", CONFIG.ESP, function(v) CONFIG.ESP = v end)
    addToggle("Caixa (Box)", CONFIG.ESPBox, function(v) CONFIG.ESPBox = v end)
    addToggle("Linha (Tracer)", CONFIG.ESPTracer, function(v) CONFIG.ESPTracer = v end)
    addToggle("Chams (Highlight)", CONFIG.ESPChams, function(v) CONFIG.ESPChams = v end)
    addToggle("Info (Nome/Vida/Dist)", CONFIG.ESPInfo, function(v) CONFIG.ESPInfo = v end)
    addToggle("Ignorar Aliados", CONFIG.ESPTeamCheck, function(v) CONFIG.ESPTeamCheck = v end)
    addSlider("Alcance ESP (studs)", 50, 1500, CONFIG.ESPDistance, function(v)
        CONFIG.ESPDistance = v
    end)

    -- Arrastar janela pelo header
    local dragging, dragStart, startPos
    header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = main.Position
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    UIS.InputEnded:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) then
            dragging = false
        end
    end)

    -- Minimizar / restaurar
    local minimized = false
    local originalSize = main.Size
    minBtn.MouseButton1Click:Connect(function()
        minimized = not minimized
        if minimized then
            main.Size = UDim2.new(0, 310, 0, 40)
            body.Visible = false
            minBtn.Text = "+"
        else
            main.Size = originalSize
            body.Visible = true
            minBtn.Text = "−"
        end
    end)

    -- Fechar / reabrir com tecla RightShift (opcional)
    closeBtn.MouseButton1Click:Connect(function()
        gui.Enabled = false
    end)

    return gui
end

local panelGui = buildPanel()

-- ====================== LOOPS ======================
RunService.RenderStepped:Connect(function()
    if not Camera then return end

    if fovCircle then
        fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
        fovCircle.Radius = CONFIG.FOV
        fovCircle.Visible = CONFIG.DrawFOV and CONFIG.AutoAim
    end

    if CONFIG.ESP then updateESP() end

    if CONFIG.AutoAim and (not CONFIG.UseKey or aimingKey) then
        local target = getClosestTarget()
        if target then aimAt(target) end
    end
end)

UIS.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.UserInputType == CONFIG.AimKey then aimingKey = true end
end)
UIS.InputEnded:Connect(function(input, gp)
    if input.UserInputType == CONFIG.AimKey then aimingKey = false end
end)

game:BindToClose(function()
    for p in pairs(espObjects) do removeESP(p) end
    if fovCircle then fovCircle:Remove() end
end)

print("[Sklip Fluxo PvP] Carregado. Painel: arraste pelo topo, minimize no botão —.")
