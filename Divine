--[[
    DIVINE HUB | Blox Fruits UI
    Version: 3.0.0
    UI inspired by the user's supplied Divine Hub concept.

    IMPORTANT:
    This release implements the interface and its local controls (navigation,
    language, minimize/restore, close, draggable window, toggles and settings).
    It does NOT contain working Blox Fruits automation modules. Combat, farming,
    fruit, teleport, server hopping and reconnect actions are clearly marked as
    pending instead of pretending to work. The supplied artwork is a visual
    reference; its exact raster texture/logo must be uploaded as a Roblox image
    asset before it can be embedded as an ImageLabel.
]]

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local LocalPlayer = Players.LocalPlayer

local function getGuiParent()
    if typeof(gethui) == "function" then
        local ok, result = pcall(gethui)
        if ok and result then return result end
    end
    return CoreGui
end

local PARENT = getGuiParent()
local oldGui = PARENT:FindFirstChild("DivineHub")
if oldGui then oldGui:Destroy() end

local COLORS = {
    black = Color3.fromRGB(5, 5, 7),
    background = Color3.fromRGB(10, 10, 12),
    panel = Color3.fromRGB(17, 17, 20),
    panel2 = Color3.fromRGB(24, 24, 28),
    panel3 = Color3.fromRGB(32, 32, 37),
    white = Color3.fromRGB(245, 245, 248),
    silver = Color3.fromRGB(190, 190, 198),
    muted = Color3.fromRGB(132, 132, 142),
    line = Color3.fromRGB(75, 75, 82),
    green = Color3.fromRGB(92, 224, 135),
    red = Color3.fromRGB(232, 91, 100),
    accent = Color3.fromRGB(220, 220, 230),
}

local LANG = {
    pt = {
        home="Início", combat="Combate", teleport="Teleporte", fruits="Frutas",
        settings="Configurações", visual="Visual", utilities="Utilitários", about="Sobre",
        online="Online", version="Versão", author="Autor", warning="Aviso",
        warningText="Use o hub com responsabilidade!", load="Carregar Script",
        welcome="Bem-vindo ao Divine Hub", description="Seu painel para Blox Fruits",
        status="Status", pending="Módulos de jogo pendentes", language="Idioma",
        reconnect="Auto-reconectar", reconnectInfo="Experimental: não garante retorno após desconexão total.",
        theme="Tema", scale="Escala da interface", notifications="Notificações",
        showFps="Mostrar FPS", showClock="Mostrar relógio", minimize="Minimizar",
        close="Fechar", enabled="ATIVADO", disabled="DESATIVADO", saved="Preferência salva nesta sessão",
        coming="Módulo ainda não conectado", combatTitle="COMBATE",
        fruitTitle="FRUTAS", teleportTitle="TELEPORTE", utilitiesTitle="UTILITÁRIOS",
        visualTitle="VISUAL", settingsTitle="CONFIGURAÇÕES", aboutTitle="SOBRE",
        autoFarm="Auto Farm", fastAttack="Ataque rápido", autoHaki="Ativar Haki automaticamente",
        bringMobs="Agrupar inimigos", autoQuest="Missão automática", autoCollect="Coletar itens",
        buyFruit="Comprar fruta do estoque", storeFruit="Armazenar frutas", collectFruit="Coletar frutas no mapa",
        randomFruit="Girar fruta aleatória", autoRaid="Raid automática", autoHop="Trocar de servidor",
        safeMode="Modo seguro", antiAfk="Anti-AFK", fpsBoost="Otimizar desempenho",
        serverInfo="Informações do servidor", playerInfo="Informações do jogador",
        languageChanged="Idioma alterado", themeDark="Preto e prata", themeLight="Claro",
        nextLanguage="Trocar idioma", homeInfo="Status: Online\nVersão: 3.0.0\nAutor: Divine Team",
        noAutomation="A interface está ativa, mas os módulos de automação ainda não foram implementados.",
    },
    en = {
        home="Home", combat="Combat", teleport="Teleport", fruits="Fruits",
        settings="Settings", visual="Visual", utilities="Utilities", about="About",
        online="Online", version="Version", author="Author", warning="Notice",
        warningText="Use the hub responsibly!", load="Load Script",
        welcome="Welcome to Divine Hub", description="Your Blox Fruits control panel",
        status="Status", pending="Gameplay modules pending", language="Language",
        reconnect="Auto reconnect", reconnectInfo="Experimental: cannot guarantee recovery after a full disconnect.",
        theme="Theme", scale="Interface scale", notifications="Notifications",
        showFps="Show FPS", showClock="Show clock", minimize="Minimize",
        close="Close", enabled="ENABLED", disabled="DISABLED", saved="Preference saved for this session",
        coming="Module not connected yet", combatTitle="COMBAT",
        fruitTitle="FRUITS", teleportTitle="TELEPORT", utilitiesTitle="UTILITIES",
        visualTitle="VISUAL", settingsTitle="SETTINGS", aboutTitle="ABOUT",
        autoFarm="Auto Farm", fastAttack="Fast attack", autoHaki="Auto enable Haki",
        bringMobs="Bring enemies", autoQuest="Auto quest", autoCollect="Collect items",
        buyFruit="Buy stock fruit", storeFruit="Store fruits", collectFruit="Collect map fruits",
        randomFruit="Roll random fruit", autoRaid="Auto raid", autoHop="Server hop",
        safeMode="Safe mode", antiAfk="Anti-AFK", fpsBoost="Optimize performance",
        serverInfo="Server information", playerInfo="Player information",
        languageChanged="Language changed", themeDark="Black and silver", themeLight="Light",
        nextLanguage="Change language", homeInfo="Status: Online\nVersion: 3.0.0\nAuthor: Divine Team",
        noAutomation="The interface is active, but gameplay automation modules have not been implemented yet.",
    },
    es = {
        home="Inicio", combat="Combate", teleport="Teletransporte", fruits="Frutas",
        settings="Configuración", visual="Visual", utilities="Utilidades", about="Acerca de",
        online="En línea", version="Versión", author="Autor", warning="Aviso",
        warningText="¡Usa el hub con responsabilidad!", load="Cargar Script",
        welcome="Bienvenido a Divine Hub", description="Tu panel para Blox Fruits",
        status="Estado", pending="Módulos del juego pendientes", language="Idioma",
        reconnect="Reconexión automática", reconnectInfo="Experimental: no garantiza volver tras una desconexión completa.",
        theme="Tema", scale="Escala de interfaz", notifications="Notificaciones",
        showFps="Mostrar FPS", showClock="Mostrar reloj", minimize="Minimizar",
        close="Cerrar", enabled="ACTIVADO", disabled="DESACTIVADO", saved="Preferencia guardada en esta sesión",
        coming="Módulo aún no conectado", combatTitle="COMBATE",
        fruitTitle="FRUTAS", teleportTitle="TELETRANSPORTE", utilitiesTitle="UTILIDADES",
        visualTitle="VISUAL", settingsTitle="CONFIGURACIÓN", aboutTitle="ACERCA DE",
        autoFarm="Auto Farm", fastAttack="Ataque rápido", autoHaki="Activar Haki automáticamente",
        bringMobs="Agrupar enemigos", autoQuest="Misión automática", autoCollect="Recoger objetos",
        buyFruit="Comprar fruta del stock", storeFruit="Guardar frutas", collectFruit="Recoger frutas del mapa",
        randomFruit="Girar fruta aleatoria", autoRaid="Raid automática", autoHop="Cambiar servidor",
        safeMode="Modo seguro", antiAfk="Anti-AFK", fpsBoost="Optimizar rendimiento",
        serverInfo="Información del servidor", playerInfo="Información del jugador",
        languageChanged="Idioma cambiado", themeDark="Negro y plata", themeLight="Claro",
        nextLanguage="Cambiar idioma", homeInfo="Estado: En línea\nVersión: 3.0.0\nAutor: Divine Team",
        noAutomation="La interfaz está activa, pero los módulos de automatización aún no están implementados.",
    }
}

local state = {
    language = "pt",
    page = "home",
    minimized = false,
    toggles = {
        safeMode = true,
        showFps = true,
        showClock = true,
    },
    scale = 1,
}

local function tr(key)
    local dict = LANG[state.language] or LANG.pt
    return dict[key] or LANG.pt[key] or key
end

local gui = Instance.new("ScreenGui")
gui.Name = "DivineHub"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = PARENT

local uiScale = Instance.new("UIScale")
uiScale.Parent = gui

local function make(className, props, parent)
    local object = Instance.new(className)
    for key, value in pairs(props or {}) do object[key] = value end
    object.Parent = parent
    return object
end

local function round(object, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius or 8)
    c.Parent = object
    return c
end

local function stroke(object, color, thickness, transparency)
    local s = Instance.new("UIStroke")
    s.Color = color or COLORS.line
    s.Thickness = thickness or 1
    s.Transparency = transparency or 0
    s.Parent = object
    return s
end

local function gradient(object, c1, c2, rotation)
    local g = Instance.new("UIGradient")
    g.Color = ColorSequence.new(c1, c2)
    g.Rotation = rotation or 0
    g.Parent = object
    return g
end

local function label(parent, value, size, color, font)
    return make("TextLabel", {
        BackgroundTransparency = 1,
        Text = value or "",
        TextColor3 = color or COLORS.white,
        TextSize = size or 13,
        Font = font or Enum.Font.Gotham,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Center,
        BorderSizePixel = 0,
    }, parent)
end

local function button(parent, value, size, position, bg)
    local b = make("TextButton", {
        Text = value,
        Size = size,
        Position = position,
        BackgroundColor3 = bg or COLORS.panel2,
        TextColor3 = COLORS.white,
        TextSize = 12,
        Font = Enum.Font.GothamSemibold,
        AutoButtonColor = false,
        BorderSizePixel = 0,
    }, parent)
    round(b, 8)
    return b
end

local main = make("Frame", {
    Name = "Main",
    Size = UDim2.fromOffset(760, 480),
    Position = UDim2.new(0.5, -380, 0.5, -240),
    BackgroundColor3 = COLORS.background,
    BorderSizePixel = 0,
    ClipsDescendants = true,
}, gui)
round(main, 15)
stroke(main, Color3.fromRGB(155, 155, 165), 1.4, 0.12)

-- Decorative monochrome header, built from native UI elements.
local header = make("Frame", {
    Name = "Header",
    Size = UDim2.new(1, 0, 0, 76),
    BackgroundColor3 = COLORS.black,
    BorderSizePixel = 0,
}, main)
round(header, 15)
gradient(header, Color3.fromRGB(4,4,6), Color3.fromRGB(39,39,45), 0)

local headerTexture = make("Frame", {
    Size = UDim2.new(1, 0, 0, 14),
    Position = UDim2.new(0,0,1,-14),
    BackgroundColor3 = COLORS.panel2,
    BackgroundTransparency = 0.18,
    BorderSizePixel = 0,
}, header)

local crown = label(header, "♛", 36, COLORS.white, Enum.Font.GothamBlack)
crown.Position = UDim2.fromOffset(17, 7)
crown.Size = UDim2.fromOffset(45, 48)
crown.TextXAlignment = Enum.TextXAlignment.Center
local brand = label(header, "DIVINE HUB", 27, COLORS.white, Enum.Font.GothamBlack)
brand.Position = UDim2.fromOffset(66, 8)
brand.Size = UDim2.fromOffset(320, 38)
brand.TextStrokeTransparency = 0.55
local brandSub = label(header, "BLOX FRUITS  •  VERSION 3.0.0", 9, COLORS.silver, Enum.Font.GothamBold)
brandSub.Position = UDim2.fromOffset(69, 43)
brandSub.Size = UDim2.fromOffset(300, 17)

-- Moon and cloud-like shapes create a built-in celestial motif without external assets.
local moon = make("Frame", {
    Size = UDim2.fromOffset(64,64), Position = UDim2.new(1,-170,0,5),
    BackgroundColor3 = Color3.fromRGB(185,185,194), BorderSizePixel = 0,
}, header)
round(moon, 40)
gradient(moon, Color3.fromRGB(235,235,240), Color3.fromRGB(75,75,85), 45)
local moonShade = make("Frame", {
    Size = UDim2.fromOffset(58,58), Position = UDim2.fromOffset(14,2),
    BackgroundColor3 = Color3.fromRGB(22,22,27), BorderSizePixel = 0,
}, moon)
round(moonShade, 40)
for i = 1, 5 do
    local cloud = make("Frame", {
        Size = UDim2.fromOffset(48 + i*8, 10 + (i%2)*4),
        Position = UDim2.new(1, -205 + i*17, 1, -18 - (i%2)*5),
        BackgroundColor3 = Color3.fromRGB(150,150,160),
        BackgroundTransparency = 0.68,
        BorderSizePixel = 0,
    }, header)
    round(cloud, 12)
end

local minimizeButton = button(header, "−", UDim2.fromOffset(34,30), UDim2.new(1,-78,0,12), COLORS.panel3)
minimizeButton.TextSize = 22
local closeButton = button(header, "×", UDim2.fromOffset(34,30), UDim2.new(1,-38,0,12), COLORS.panel3)
closeButton.TextSize = 22
local runtimeLabel = label(header, "", 9, COLORS.silver, Enum.Font.GothamSemibold)
runtimeLabel.Position = UDim2.new(1,-330,0,49)
runtimeLabel.Size = UDim2.fromOffset(145,15)
runtimeLabel.TextXAlignment = Enum.TextXAlignment.Right

local sidebar = make("Frame", {
    Name = "Sidebar",
    Position = UDim2.fromOffset(10, 86),
    Size = UDim2.fromOffset(178, 384),
    BackgroundColor3 = COLORS.panel,
    BorderSizePixel = 0,
}, main)
round(sidebar, 12)
stroke(sidebar, COLORS.line, 1, 0.35)

local sideLogo = label(sidebar, "♛", 30, COLORS.white, Enum.Font.GothamBlack)
sideLogo.Size = UDim2.new(1,0,0,42)
sideLogo.Position = UDim2.fromOffset(0,7)
sideLogo.TextXAlignment = Enum.TextXAlignment.Center
local sideBrand = label(sidebar, "DIVINE HUB", 17, COLORS.white, Enum.Font.GothamBlack)
sideBrand.Size = UDim2.new(1,0,0,24)
sideBrand.Position = UDim2.fromOffset(0,43)
sideBrand.TextXAlignment = Enum.TextXAlignment.Center
local sideLine = make("Frame", {Position=UDim2.fromOffset(16,72),Size=UDim2.new(1,-32,0,1),BackgroundColor3=COLORS.line,BorderSizePixel=0}, sidebar)

local navHolder = make("Frame", {
    Position = UDim2.fromOffset(9, 82),
    Size = UDim2.new(1,-18,1,-91),
    BackgroundTransparency = 1,
}, sidebar)
local navLayout = Instance.new("UIListLayout")
navLayout.Padding = UDim.new(0, 6)
navLayout.SortOrder = Enum.SortOrder.LayoutOrder
navLayout.Parent = navHolder

local content = make("Frame", {
    Name = "Content",
    Position = UDim2.fromOffset(198, 86),
    Size = UDim2.new(1,-208,1,-96),
    BackgroundColor3 = COLORS.panel,
    BorderSizePixel = 0,
}, main)
round(content, 12)
stroke(content, COLORS.line, 1, 0.4)

local footer = label(main, "DIVINE TEAM  •  BETA", 9, COLORS.muted, Enum.Font.GothamBold)
footer.Position = UDim2.new(0, 16, 1, -18)
footer.Size = UDim2.fromOffset(160, 12)

local pages = {}
local navButtons = {}
local pageNames = {
    {"home","⌂"}, {"combat","⚔"}, {"teleport","⌖"}, {"fruits","✿"},
    {"settings","⚙"}, {"visual","◉"}, {"utilities","🔧"}, {"about","ⓘ"},
}

local function notify(message)
    local toast = make("TextLabel", {
        AnchorPoint = Vector2.new(0.5,1),
        Position = UDim2.new(0.5,0,1,-12),
        Size = UDim2.fromOffset(330,34),
        BackgroundColor3 = COLORS.panel3,
        TextColor3 = COLORS.white,
        Text = message,
        TextSize = 11,
        Font = Enum.Font.GothamSemibold,
        BorderSizePixel = 0,
        ZIndex = 20,
    }, main)
    round(toast, 8)
    stroke(toast, COLORS.silver, 1, 0.35)
    task.delay(2.2, function()
        if toast and toast.Parent then toast:Destroy() end
    end)
end

local function createPage(name)
    local page = make("ScrollingFrame", {
        Name = name,
        Size = UDim2.new(1,-20,1,-20),
        Position = UDim2.fromOffset(10,10),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = COLORS.silver,
        CanvasSize = UDim2.new(0,0,0,0),
        Visible = false,
    }, content)
    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0,8)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = page
    layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.new(0,0,0,layout.AbsoluteContentSize.Y+12)
    end)
    pages[name] = page
    return page
end

for _, item in ipairs(pageNames) do createPage(item[1]) end

local function clearPage(page)
    for _, child in ipairs(page:GetChildren()) do
        if child:IsA("GuiObject") and not child:IsA("UIListLayout") then child:Destroy() end
    end
end

local function addHeading(page, value)
    local h = label(page, value, 15, COLORS.white, Enum.Font.GothamBlack)
    h.Size = UDim2.new(1,-8,0,27)
    h.Position = UDim2.fromOffset(4,0)
    return h
end

local function addInfoCard(page, heading, body)
    local card = make("Frame", {
        Size = UDim2.new(1,-8,0,84),
        BackgroundColor3 = COLORS.panel2,
        BorderSizePixel = 0,
    }, page)
    round(card, 9)
    stroke(card, COLORS.line, 1, 0.5)
    local h = label(card, heading, 12, COLORS.white, Enum.Font.GothamBold)
    h.Position = UDim2.fromOffset(13,8)
    h.Size = UDim2.new(1,-26,0,20)
    local b = label(card, body, 11, COLORS.silver, Enum.Font.Gotham)
    b.Position = UDim2.fromOffset(13,31)
    b.Size = UDim2.new(1,-26,0,44)
    b.TextWrapped = true
    b.TextYAlignment = Enum.TextYAlignment.Top
    return card
end

local function addToggle(page, key, titleText, description)
    local row = make("Frame", {
        Size = UDim2.new(1,-8,0,description and 54 or 42),
        BackgroundColor3 = COLORS.panel2,
        BorderSizePixel = 0,
    }, page)
    round(row, 8)
    local title = label(row, titleText, 11, COLORS.white, Enum.Font.GothamSemibold)
    title.Position = UDim2.fromOffset(12, description and 5 or 0)
    title.Size = UDim2.new(1,-80,0,description and 22 or 42)
    if description then
        local desc = label(row, description, 9, COLORS.muted, Enum.Font.Gotham)
        desc.Position = UDim2.fromOffset(12,27)
        desc.Size = UDim2.new(1,-80,0,17)
    end
    local on = state.toggles[key] == true
    local switch = button(row, "", UDim2.fromOffset(42,22), UDim2.new(1,-55,0.5,-11), on and COLORS.white or COLORS.panel3)
    round(switch, 20)
    local knob = make("Frame", {
        Size = UDim2.fromOffset(16,16),
        Position = on and UDim2.new(1,-19,0,3) or UDim2.fromOffset(3,3),
        BackgroundColor3 = on and COLORS.black or COLORS.silver,
        BorderSizePixel = 0,
    }, switch)
    round(knob, 20)
    local function refresh()
        local active = state.toggles[key] == true
        TweenService:Create(switch, TweenInfo.new(0.12), {BackgroundColor3 = active and COLORS.white or COLORS.panel3}):Play()
        TweenService:Create(knob, TweenInfo.new(0.12), {
            Position = active and UDim2.new(1,-19,0,3) or UDim2.fromOffset(3,3),
            BackgroundColor3 = active and COLORS.black or COLORS.silver,
        }):Play()
    end
    switch.MouseButton1Click:Connect(function()
        state.toggles[key] = not state.toggles[key]
        refresh()
        if key ~= "showFps" and key ~= "showClock" and key ~= "safeMode" then
            notify(tr("coming"))
        end
    end)
    return row
end

local function addAction(page, titleText, detail, callback)
    local row = make("Frame", {Size=UDim2.new(1,-8,0,48),BackgroundColor3=COLORS.panel2,BorderSizePixel=0}, page)
    round(row,8)
    local l = label(row,titleText,11,COLORS.white,Enum.Font.GothamSemibold)
    l.Position=UDim2.fromOffset(12,0)
    l.Size=UDim2.new(1,-120,1,0)
    local b = button(row,detail or "Abrir",UDim2.fromOffset(94,30),UDim2.new(1,-105,0.5,-15),COLORS.panel3)
    b.MouseButton1Click:Connect(callback)
    return row
end

local function addHome()
    local page = pages.home
    clearPage(page)
    local hero = make("Frame", {
        Size=UDim2.new(1,-8,0,245),
        BackgroundColor3=COLORS.black,
        BorderSizePixel=0,
    }, page)
    round(hero,12)
    stroke(hero,COLORS.silver,1,0.18)
    gradient(hero,Color3.fromRGB(4,4,6),Color3.fromRGB(38,38,44),35)

    local heroCrown = label(hero,"♛",58,COLORS.white,Enum.Font.GothamBlack)
    heroCrown.Position=UDim2.new(0,0,0,28)
    heroCrown.Size=UDim2.new(1,0,0,65)
    heroCrown.TextXAlignment=Enum.TextXAlignment.Center
    local h
