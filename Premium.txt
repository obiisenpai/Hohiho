--[[
    ============================================================
    Swroyx | Premium UI Framework
    Author: pro
    Version: 1.0.0
    ============================================================
    Features:
      • Intro Splash Sequence (5s vignette + glowing "Swroyx")
      • Notification Pop-up "[ Thành công ]"
      • Main Menu UI (Dark/Deep Blue theme, Avatar ID 16060333448)
      • Toggle Controller [ Hide ] / [ Show ]
      • Tab system (compatible with nested code injection)
    ============================================================
    Usage (loadstring from GitHub):
        loadstring(game:HttpGet("https://raw.githubusercontent.com/<user>/<repo>/main/Swroyx_Premium.lua"))()
    ============================================================
--]]

----------------------------------------------------------------
-- SERVICES
----------------------------------------------------------------
local Players          = game:GetService("Players")
local CoreGui          = game:GetService("CoreGui")
local TweenService     = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService       = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui   = LocalPlayer:WaitForChild("PlayerGui")

----------------------------------------------------------------
-- THEME (Deep Blue / Dark Mode)
----------------------------------------------------------------
local Theme = {
    DeepBlue       = Color3.fromRGB(8, 14, 28),     -- Vignette outer
    BackgroundDark = Color3.fromRGB(15, 22, 38),    -- Main bg
    PanelDark      = Color3.fromRGB(20, 28, 46),    -- Panel
    PanelDarker    = Color3.fromRGB(14, 20, 34),    -- Inner panels
    Border         = Color3.fromRGB(40, 60, 95),    -- Subtle border
    Accent         = Color3.fromRGB(0, 200, 220),   -- Cyan accent (sliders, buttons)
    AccentLight    = Color3.fromRGB(80, 200, 255),  -- Light blue (toggle button)
    TextPrimary    = Color3.fromRGB(235, 240, 250),
    TextDim        = Color3.fromRGB(150, 165, 190),
    Success        = Color3.fromRGB(60, 200, 120),
    White          = Color3.fromRGB(255, 255, 255),
}

----------------------------------------------------------------
-- HELPERS
----------------------------------------------------------------
local function new(class, props, children)
    local inst = Instance.new(class)
    if props then
        for k, v in pairs(props) do
            if k ~= "Parent" then inst[k] = v end
        end
        if props.Parent then inst.Parent = props.Parent end
    end
    if children then
        for _, c in ipairs(children) do c.Parent = inst end
    end
    return inst
end

local function corner(parent, radius)
    return new("UICorner", {Parent = parent, CornerRadius = UDim.new(0, radius or 8)})
end

local function stroke(parent, color, thickness, transparency)
    return new("UIStroke", {
        Parent = parent,
        Color = color or Theme.Border,
        Thickness = thickness or 1,
        Transparency = transparency or 0,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
    })
end

local function tween(obj, time, props, style, dir)
    local info = TweenInfo.new(time or 0.25,
        style or Enum.EasingStyle.Quad,
        dir   or Enum.EasingDirection.Out)
    local t = TweenService:Create(obj, info, props)
    t:Play()
    return t
end

----------------------------------------------------------------
-- CLEAN OLD INSTANCES (re-execute safe)
----------------------------------------------------------------
local function destroyIfExists(parent, name)
    local g = parent:FindFirstChild(name)
    if g then g:Destroy() end
end
destroyIfExists(CoreGui,   "SwroyxPremium")
destroyIfExists(CoreGui,   "SwroyxIntro")
destroyIfExists(CoreGui,   "SwroyxNotify")
destroyIfExists(CoreGui,   "SwroyxToggle")
destroyIfExists(PlayerGui, "SwroyxPremium")
destroyIfExists(PlayerGui, "SwroyxIntro")
destroyIfExists(PlayerGui, "SwroyxNotify")
destroyIfExists(PlayerGui, "SwroyxToggle")

----------------------------------------------------------------
-- SAFE PARENT (Executor CoreGui or fallback to PlayerGui)
----------------------------------------------------------------
local function safeParent(gui)
    local ok = pcall(function()
        gui.Parent = CoreGui
    end)
    if not ok then
        gui.Parent = PlayerGui
    end
    return gui
end

----------------------------------------------------------------
-- 1. INTRO SPLASH SEQUENCE (5 seconds)
----------------------------------------------------------------
local function PlayIntro(onFinished)
    local introGui = new("ScreenGui", {
        Name = "SwroyxIntro",
        IgnoreGuiInset = true,
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        DisplayOrder = 9999,
    })
    safeParent(introGui)

    -- Base black layer
    local base = new("Frame", {
        Parent = introGui,
        Size = UDim2.fromScale(1, 1),
        BackgroundColor3 = Color3.fromRGB(0, 0, 0),
        BackgroundTransparency = 0,
        BorderSizePixel = 0,
    })

    -- Vignette: deep blue at edges, fading to transparent center using radial gradient.
    local vignette = new("ImageLabel", {
        Parent = introGui,
        Size = UDim2.fromScale(1, 1),
        BackgroundColor3 = Theme.DeepBlue,
        BackgroundTransparency = 0,
        BorderSizePixel = 0,
        Image = "rbxassetid://5028857084",  -- soft radial gradient asset (transparent center)
        ImageTransparency = 0,
        ScaleType = Enum.ScaleType.Stretch,
        ImageColor3 = Color3.fromRGB(0, 0, 0),
    })
    -- Use a UIGradient overlay to brighten center (white) and keep edges dark blue.
    local centerGlow = new("Frame", {
        Parent = introGui,
        Size = UDim2.fromScale(1, 1),
        BackgroundColor3 = Theme.DeepBlue,
        BackgroundTransparency = 0,
        BorderSizePixel = 0,
    })
    local grad = new("UIGradient", {
        Parent = centerGlow,
        Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0.00, 1.00),
            NumberSequenceKeypoint.new(0.45, 0.55),
            NumberSequenceKeypoint.new(1.00, 0.00),
        }),
        Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, Theme.DeepBlue),
            ColorSequenceKeypoint.new(1, Theme.DeepBlue),
        }),
        Rotation = 0,
    })
    -- Simulate radial: use two overlapping gradients (rotated) to bias darker on edges.
    local centerGlow2 = centerGlow:Clone()
    centerGlow2.Parent = introGui
    centerGlow2:FindFirstChildOfClass("UIGradient").Rotation = 90

    -- White screen border / outline (viền trắng ở rìa màn hình)
    local borderFrame = new("Frame", {
        Parent = introGui,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
    })
    new("UIStroke", {
        Parent = borderFrame,
        Color = Theme.White,
        Thickness = 3,
        Transparency = 0.15,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
    })

    -- Center "Swroyx" text with glow
    local centerHolder = new("Frame", {
        Parent = introGui,
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(600, 180),
        BackgroundTransparency = 1,
    })

    -- Glow (blurred copies behind text)
    for i = 1, 4 do
        local glow = new("TextLabel", {
            Parent = centerHolder,
            Size = UDim2.fromScale(1, 1),
            BackgroundTransparency = 1,
            Text = "Swroyx",
            Font = Enum.Font.GothamBold,
            TextColor3 = Theme.White,
            TextSize = 96,
            TextTransparency = 0.55 + (i * 0.05),
            TextStrokeTransparency = 0.7,
            TextStrokeColor3 = Theme.White,
            ZIndex = 2,
        })
        glow.Name = "Glow" .. i
    end

    local mainText = new("TextLabel", {
        Parent = centerHolder,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        Text = "Swroyx",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.White,
        TextSize = 96,
        TextTransparency = 1,  -- start hidden, fade in
        TextStrokeTransparency = 1,
        TextStrokeColor3 = Theme.White,
        ZIndex = 5,
    })

    -- Animation timeline (total 5s)
    -- 0.0 -> 0.8s : fade in text + glow
    tween(mainText, 0.8, {TextTransparency = 0, TextStrokeTransparency = 0.4})
    for i = 1, 4 do
        local g = centerHolder:FindFirstChild("Glow" .. i)
        if g then
            tween(g, 0.8, {TextTransparency = 0.55 + (i * 0.05) - 0.2})
        end
    end

    -- 0.8 -> 4.2s : subtle pulse
    task.spawn(function()
        local t0 = tick()
        while tick() - t0 < 3.4 and mainText.Parent do
            local p = (math.sin((tick() - t0) * 2) + 1) / 2
            mainText.TextStrokeTransparency = 0.4 - p * 0.3
            for i = 1, 4 do
                local g = centerHolder:FindFirstChild("Glow" .. i)
                if g then
                    g.TextTransparency = (0.55 + i * 0.05 - 0.2) - p * 0.1
                end
            end
            RunService.RenderStepped:Wait()
        end
    end)

    -- 4.2 -> 5.0s : fade everything out
    task.delay(4.2, function()
        tween(mainText,    0.7, {TextTransparency = 1, TextStrokeTransparency = 1})
        tween(base,        0.7, {BackgroundTransparency = 1})
        tween(vignette,    0.7, {BackgroundTransparency = 1, ImageTransparency = 1})
        tween(centerGlow,  0.7, {BackgroundTransparency = 1})
        tween(centerGlow2, 0.7, {BackgroundTransparency = 1})
        for i = 1, 4 do
            local g = centerHolder:FindFirstChild("Glow" .. i)
            if g then tween(g, 0.7, {TextTransparency = 1}) end
        end
        local s = borderFrame:FindFirstChildOfClass("UIStroke")
        if s then tween(s, 0.7, {Transparency = 1}) end

        task.wait(0.8)
        if introGui then introGui:Destroy() end
        if onFinished then onFinished() end
    end)
end

----------------------------------------------------------------
-- 2. NOTIFICATION POP-UP "[ Thành công ]"
----------------------------------------------------------------
local function ShowNotification(text, duration)
    text = text or "[ Thành công ]"
    duration = duration or 5

    local notifyGui = CoreGui:FindFirstChild("SwroyxNotify")
        or PlayerGui:FindFirstChild("SwroyxNotify")
    if not notifyGui then
        notifyGui = new("ScreenGui", {
            Name = "SwroyxNotify",
            IgnoreGuiInset = true,
            ResetOnSpawn = false,
            DisplayOrder = 9998,
        })
        safeParent(notifyGui)
    end

    local card = new("Frame", {
        Parent = notifyGui,
        AnchorPoint = Vector2.new(1, 0),
        Position = UDim2.new(1, 20, 0, 20),  -- start off-screen right
        Size = UDim2.fromOffset(260, 56),
        BackgroundColor3 = Theme.PanelDark,
        BorderSizePixel = 0,
    })
    corner(card, 10)
    stroke(card, Theme.Accent, 1.2, 0.4)

    -- Left accent bar
    local bar = new("Frame", {
        Parent = card,
        Size = UDim2.new(0, 4, 1, -16),
        Position = UDim2.fromOffset(10, 8),
        BackgroundColor3 = Theme.Accent,
        BorderSizePixel = 0,
    })
    corner(bar, 2)

    new("TextLabel", {
        Parent = card,
        Position = UDim2.fromOffset(24, 0),
        Size = UDim2.new(1, -32, 1, 0),
        BackgroundTransparency = 1,
        Text = text,
        Font = Enum.Font.GothamSemibold,
        TextColor3 = Theme.TextPrimary,
        TextSize = 14,
        TextXAlignment = Enum.TextXAlignment.Left,
    })

    -- Slide in
    tween(card, 0.4, {Position = UDim2.new(1, -20, 0, 20)},
        Enum.EasingStyle.Back, Enum.EasingDirection.Out)

    task.delay(duration, function()
        if card and card.Parent then
            local t = tween(card, 0.35, {Position = UDim2.new(1, 20, 0, 20)})
            t.Completed:Connect(function() card:Destroy() end)
        end
    end)
end

----------------------------------------------------------------
-- 3. MAIN UI FRAMEWORK
----------------------------------------------------------------
local Library = {}
Library.__index = Library
Library.Tabs = {}
Library.CurrentTab = nil

local function BuildMainUI()
    local screen = new("ScreenGui", {
        Name = "SwroyxPremium",
        IgnoreGuiInset = true,
        ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
        DisplayOrder = 9000,
    })
    safeParent(screen)

    -- Main window
    local main = new("Frame", {
        Parent = screen,
        Name = "Main",
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(720, 460),
        BackgroundColor3 = Theme.BackgroundDark,
        BorderSizePixel = 0,
    })
    corner(main, 14)
    stroke(main, Theme.Border, 1, 0.3)

    -- Subtle outer glow stroke
    new("UIStroke", {
        Parent = main,
        Color = Theme.Accent,
        Thickness = 1,
        Transparency = 0.85,
    })

    -- ============== SIDEBAR ==============
    local sidebar = new("Frame", {
        Parent = main,
        Name = "Sidebar",
        Size = UDim2.new(0, 180, 1, 0),
        BackgroundColor3 = Theme.PanelDark,
        BorderSizePixel = 0,
    })
    corner(sidebar, 14)
    -- Cover right corners (so only left is rounded visually)
    new("Frame", {
        Parent = sidebar,
        Size = UDim2.new(0, 14, 1, 0),
        Position = UDim2.new(1, -14, 0, 0),
        BackgroundColor3 = Theme.PanelDark,
        BorderSizePixel = 0,
    })

    -- Avatar (rbxassetid://16060333448) - rounded
    local avatarHolder = new("Frame", {
        Parent = sidebar,
        Position = UDim2.fromOffset(16, 14),
        Size = UDim2.fromOffset(48, 48),
        BackgroundColor3 = Theme.PanelDarker,
        BorderSizePixel = 0,
    })
    corner(avatarHolder, 12)
    stroke(avatarHolder, Theme.Accent, 1, 0.5)

    new("ImageLabel", {
        Parent = avatarHolder,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        Image = "rbxassetid://16060333448",
        ScaleType = Enum.ScaleType.Crop,
    }, {
        new("UICorner", {CornerRadius = UDim.new(0, 12)}),
    })

    -- Title block
    local titleHolder = new("Frame", {
        Parent = sidebar,
        Position = UDim2.fromOffset(74, 14),
        Size = UDim2.new(1, -82, 0, 48),
        BackgroundTransparency = 1,
    })

    new("TextLabel", {
        Parent = titleHolder,
        Size = UDim2.new(1, 0, 0, 22),
        BackgroundTransparency = 1,
        Text = "Swroyx | Premium",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.TextPrimary,
        TextSize = 14,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextYAlignment = Enum.TextYAlignment.Top,
    })
    new("TextLabel", {
        Parent = titleHolder,
        Position = UDim2.fromOffset(0, 24),
        Size = UDim2.new(1, 0, 0, 16),
        BackgroundTransparency = 1,
        Text = "By: pro",
        Font = Enum.Font.Gotham,
        TextColor3 = Theme.Accent,
        TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left,
    })

    -- Divider under header
    new("Frame", {
        Parent = sidebar,
        Position = UDim2.fromOffset(16, 76),
        Size = UDim2.new(1, -32, 0, 1),
        BackgroundColor3 = Theme.Border,
        BackgroundTransparency = 0.4,
        BorderSizePixel = 0,
    })

    -- Tab list container
    local tabList = new("ScrollingFrame", {
        Parent = sidebar,
        Position = UDim2.fromOffset(10, 90),
        Size = UDim2.new(1, -20, 1, -130),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 2,
        ScrollBarImageColor3 = Theme.Accent,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
    })
    new("UIListLayout", {
        Parent = tabList,
        Padding = UDim.new(0, 6),
        SortOrder = Enum.SortOrder.LayoutOrder,
    })
    new("UIPadding", {
        Parent = tabList,
        PaddingLeft = UDim.new(0, 4),
        PaddingRight = UDim.new(0, 4),
    })

    -- Footer (author chip)
    new("TextLabel", {
        Parent = sidebar,
        AnchorPoint = Vector2.new(0, 1),
        Position = UDim2.new(0, 16, 1, -14),
        Size = UDim2.new(1, -32, 0, 16),
        BackgroundTransparency = 1,
        Text = "v1.0.0  •  By: pro",
        Font = Enum.Font.Gotham,
        TextColor3 = Theme.TextDim,
        TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left,
    })

    -- ============== CONTENT AREA ==============
    local content = new("Frame", {
        Parent = main,
        Name = "Content",
        Position = UDim2.fromOffset(180, 0),
        Size = UDim2.new(1, -180, 1, 0),
        BackgroundTransparency = 1,
    })

    -- Top bar
    local topbar = new("Frame", {
        Parent = content,
        Size = UDim2.new(1, 0, 0, 44),
        BackgroundTransparency = 1,
    })
    new("TextLabel", {
        Parent = topbar,
        Name = "TabTitle",
        Position = UDim2.fromOffset(20, 0),
        Size = UDim2.new(1, -120, 1, 0),
        BackgroundTransparency = 1,
        Text = "Home",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.TextPrimary,
        TextSize = 16,
        TextXAlignment = Enum.TextXAlignment.Left,
    })

    -- Minimize "v" button (top right of each panel) - cosmetic, uses toggle
    local chevron = new("TextButton", {
        Parent = topbar,
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -16, 0.5, 0),
        Size = UDim2.fromOffset(28, 28),
        BackgroundColor3 = Theme.PanelDark,
        BorderSizePixel = 0,
        Text = "v",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.TextDim,
        TextSize = 14,
    })
    corner(chevron, 8)

    -- Content holder (where tab pages render)
    local pages = new("Frame", {
        Parent = content,
        Name = "Pages",
        Position = UDim2.fromOffset(0, 44),
        Size = UDim2.new(1, 0, 1, -44),
        BackgroundTransparency = 1,
    })

    -- Make window draggable
    local dragging, dragStart, startPos
    main.Active = true
    main.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging  = true
            dragStart = input.Position
            startPos  = main.Position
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
            main.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)

    return screen, main, tabList, pages, topbar
end

----------------------------------------------------------------
-- TAB / COMPONENT BUILDERS
----------------------------------------------------------------
local screenGui, mainFrame, tabList, pages, topbar = BuildMainUI()

local function selectTab(tab)
    for _, t in pairs(Library.Tabs) do
        t.Page.Visible = false
        t.Button.BackgroundColor3 = Theme.PanelDark
        t.Label.TextColor3 = Theme.TextDim
        local s = t.Button:FindFirstChildOfClass("UIStroke")
        if s then s.Transparency = 1 end
    end
    tab.Page.Visible = true
    tab.Button.BackgroundColor3 = Theme.PanelDarker
    tab.Label.TextColor3 = Theme.Accent
    local s = tab.Button:FindFirstChildOfClass("UIStroke")
    if s then s.Transparency = 0.4 end
    topbar.TabTitle.Text = tab.Name
    Library.CurrentTab = tab
end

function Library:CreateTab(name)
    local tabBtn = new("TextButton", {
        Parent = tabList,
        Size = UDim2.new(1, 0, 0, 34),
        BackgroundColor3 = Theme.PanelDark,
        BorderSizePixel = 0,
        AutoButtonColor = false,
        Text = "",
    })
    corner(tabBtn, 8)
    stroke(tabBtn, Theme.Accent, 1, 1)

    local lbl = new("TextLabel", {
        Parent = tabBtn,
        Size = UDim2.new(1, -16, 1, 0),
        Position = UDim2.fromOffset(12, 0),
        BackgroundTransparency = 1,
        Text = name,
        Font = Enum.Font.GothamSemibold,
        TextColor3 = Theme.TextDim,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
    })

    local page = new("ScrollingFrame", {
        Parent = pages,
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        ScrollBarImageColor3 = Theme.Accent,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        Visible = false,
    })
    new("UIListLayout", {
        Parent = page,
        Padding = UDim.new(0, 10),
        SortOrder = Enum.SortOrder.LayoutOrder,
    })
    new("UIPadding", {
        Parent = page,
        PaddingTop    = UDim.new(0, 6),
        PaddingBottom = UDim.new(0, 16),
        PaddingLeft   = UDim.new(0, 18),
        PaddingRight  = UDim.new(0, 18),
    })

    local tabObj = {Name = name, Button = tabBtn, Label = lbl, Page = page}

    tabBtn.MouseButton1Click:Connect(function() selectTab(tabObj) end)

    table.insert(Library.Tabs, tabObj)
    if #Library.Tabs == 1 then selectTab(tabObj) end

    -- ----- Component API -----
    local Tab = {}

    local function sectionRow(parent, label)
        local row = new("Frame", {
            Parent = parent,
            Size = UDim2.new(1, 0, 0, 44),
            BackgroundColor3 = Theme.PanelDark,
            BorderSizePixel = 0,
        })
        corner(row, 10)
        stroke(row, Theme.Border, 1, 0.6)
        if label then
            new("TextLabel", {
                Parent = row,
                Position = UDim2.fromOffset(14, 0),
                Size = UDim2.new(0.6, 0, 1, 0),
                BackgroundTransparency = 1,
                Text = label,
                Font = Enum.Font.GothamSemibold,
                TextColor3 = Theme.TextPrimary,
                TextSize = 13,
                TextXAlignment = Enum.TextXAlignment.Left,
            })
        end
        return row
    end

    function Tab:CreateToggle(text, default, callback)
        local row = sectionRow(page, text)
        local state = default and true or false

        local box = new("Frame", {
            Parent = row,
            AnchorPoint = Vector2.new(1, 0.5),
            Position = UDim2.new(1, -14, 0.5, 0),
            Size = UDim2.fromOffset(40, 20),
            BackgroundColor3 = state and Theme.Accent or Theme.PanelDarker,
            BorderSizePixel = 0,
        })
        corner(box, 10)
        stroke(box, Theme.Border, 1, 0.5)

        local knob = new("Frame", {
            Parent = box,
            AnchorPoint = Vector2.new(0, 0.5),
            Position = UDim2.new(state and 1 or 0, state and -18 or 2, 0.5, 0),
            Size = UDim2.fromOffset(16, 16),
            BackgroundColor3 = Theme.White,
            BorderSizePixel = 0,
        })
        corner(knob, 8)

        local btn = new("TextButton", {
            Parent = row,
            Size = UDim2.fromScale(1, 1),
            BackgroundTransparency = 1,
            Text = "",
        })

        btn.MouseButton1Click:Connect(function()
            state = not state
            tween(box,  0.2, {BackgroundColor3 = state and Theme.Accent or Theme.PanelDarker})
            tween(knob, 0.2, {Position = UDim2.new(state and 1 or 0,
                                                    state and -18 or 2, 0.5, 0)})
            if callback then pcall(callback, state) end
        end)
        return row
    end

    function Tab:CreateSlider(text, min, max, default, callback)
        min = min or 0; max = max or 100; default = default or min
        local row = new("Frame", {
            Parent = page,
            Size = UDim2.new(1, 0, 0, 60),
            BackgroundColor3 = Theme.PanelDark,
            BorderSizePixel = 0,
        })
        corner(row, 10)
        stroke(row, Theme.Border, 1, 0.6)

        new("TextLabel", {
            Parent = row,
            Position = UDim2.fromOffset(14, 6),
            Size = UDim2.new(1, -28, 0, 18),
            BackgroundTransparency = 1,
            Text = text,
            Font = Enum.Font.GothamSemibold,
            TextColor3 = Theme.TextPrimary,
            TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Left,
        })
        local valueLbl = new("TextLabel", {
            Parent = row,
            AnchorPoint = Vector2.new(1, 0),
            Position = UDim2.new(1, -14, 0, 6),
            Size = UDim2.fromOffset(60, 18),
            BackgroundTransparency = 1,
            Text = tostring(default),
            Font = Enum.Font.GothamSemibold,
            TextColor3 = Theme.Accent,
            TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Right,
        })

        local track = new("Frame", {
            Parent = row,
            Position = UDim2.fromOffset(14, 36),
            Size = UDim2.new(1, -28, 0, 6),
            BackgroundColor3 = Theme.PanelDarker,
            BorderSizePixel = 0,
        })
        corner(track, 6)

        local fill = new("Frame", {
            Parent = track,
            Size = UDim2.fromScale((default - min) / (max - min), 1),
            BackgroundColor3 = Theme.Accent,
            BorderSizePixel = 0,
        })
        corner(fill, 6)

        local knob = new("Frame", {
            Parent = track,
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.new((default - min) / (max - min), 0, 0.5, 0),
            Size = UDim2.fromOffset(14, 14),
            BackgroundColor3 = Theme.White,
            BorderSizePixel = 0,
            ZIndex = 3,
        })
        corner(knob, 7)

        local sliderBtn = new("TextButton", {
            Parent = track,
            Size = UDim2.new(1, 0, 1, 12),
            Position = UDim2.fromOffset(0, -6),
            BackgroundTransparency = 1,
            Text = "",
        })

        local function updateFromX(x)
            local rel = math.clamp((x - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
            local val = math.floor(min + (max - min) * rel + 0.5)
            fill.Size      = UDim2.fromScale(rel, 1)
            knob.Position  = UDim2.new(rel, 0, 0.5, 0)
            valueLbl.Text  = tostring(val)
            if callback then pcall(callback, val) end
        end

        local heldDown = false
        sliderBtn.MouseButton1Down:Connect(function() heldDown = true end)
        UserInputService.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1
                or input.UserInputType == Enum.UserInputType.Touch then
                heldDown = false
            end
        end)
        UserInputService.InputChanged:Connect(function(input)
            if heldDown and (input.UserInputType == Enum.UserInputType.MouseMovement
                or input.UserInputType == Enum.UserInputType.Touch) then
                updateFromX(input.Position.X)
            end
        end)
        sliderBtn.MouseButton1Click:Connect(function()
            updateFromX(UserInputService:GetMouseLocation().X)
        end)
        return row
    end

    function Tab:CreateDropdown(text, options, callback)
        options = options or {}
        local open = false
        local row = new("Frame", {
            Parent = page,
            Size = UDim2.new(1, 0, 0, 36),
            BackgroundColor3 = Theme.PanelDark,
            BorderSizePixel = 0,
            ClipsDescendants = true,
        })
        corner(row, 10)
        stroke(row, Theme.Border, 1, 0.6)

        local header = new("TextButton", {
            Parent = row,
            Size = UDim2.new(1, 0, 0, 36),
            BackgroundTransparency = 1,
            Text = "",
            AutoButtonColor = false,
        })
        local lbl = new("TextLabel", {
            Parent = header,
            Position = UDim2.fromOffset(14, 0),
            Size = UDim2.new(1, -40, 1, 0),
            BackgroundTransparency = 1,
            Text = text or "Select",
            Font = Enum.Font.GothamSemibold,
            TextColor3 = Theme.TextPrimary,
            TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Left,
        })
        new("TextLabel", {
            Parent = header,
            AnchorPoint = Vector2.new(1, 0.5),
            Position = UDim2.new(1, -14, 0.5, 0),
            Size = UDim2.fromOffset(20, 20),
            BackgroundTransparency = 1,
            Text = "v",
            Font = Enum.Font.GothamBold,
            TextColor3 = Theme.TextDim,
            TextSize = 12,
        })

        local list = new("Frame", {
            Parent = row,
            Position = UDim2.fromOffset(0, 36),
            Size = UDim2.new(1, 0, 0, 0),
            BackgroundTransparency = 1,
        })
        new("UIListLayout", {Parent = list, SortOrder = Enum.SortOrder.LayoutOrder})

        for _, opt in ipairs(options) do
            local b = new("TextButton", {
                Parent = list,
                Size = UDim2.new(1, 0, 0, 28),
                BackgroundColor3 = Theme.PanelDarker,
                BorderSizePixel = 0,
                Text = "  " .. tostring(opt),
                Font = Enum.Font.Gotham,
                TextColor3 = Theme.TextPrimary,
                TextSize = 12,
                TextXAlignment = Enum.TextXAlignment.Left,
                AutoButtonColor = false,
            })
            b.MouseEnter:Connect(function()
                b.BackgroundColor3 = Theme.PanelDark
            end)
            b.MouseLeave:Connect(function()
                b.BackgroundColor3 = Theme.PanelDarker
            end)
            b.MouseButton1Click:Connect(function()
                lbl.Text = tostring(opt)
                if callback then pcall(callback, opt) end
                open = false
                tween(row, 0.2, {Size = UDim2.new(1, 0, 0, 36)})
            end)
        end

        header.MouseButton1Click:Connect(function()
            open = not open
            local h = open and (36 + #options * 28) or 36
            tween(row, 0.2, {Size = UDim2.new(1, 0, 0, h)})
        end)
        return row
    end

    function Tab:CreateButton(text, callback)
        local btn = new("TextButton", {
            Parent = page,
            Size = UDim2.new(1, 0, 0, 36),
            BackgroundColor3 = Theme.Accent,
            BorderSizePixel = 0,
            Text = text or "Button",
            Font = Enum.Font.GothamBold,
            TextColor3 = Color3.fromRGB(10, 22, 40),
            TextSize = 13,
            AutoButtonColor = false,
        })
        corner(btn, 10)
        btn.MouseEnter:Connect(function()
            tween(btn, 0.15, {BackgroundColor3 = Theme.AccentLight})
        end)
        btn.MouseLeave:Connect(function()
            tween(btn, 0.15, {BackgroundColor3 = Theme.Accent})
        end)
        btn.MouseButton1Click:Connect(function()
            if callback then pcall(callback) end
        end)
        return btn
    end

    function Tab:CreateLabel(text)
        local lbl = new("TextLabel", {
            Parent = page,
            Size = UDim2.new(1, 0, 0, 22),
            BackgroundTransparency = 1,
            Text = text or "",
            Font = Enum.Font.Gotham,
            TextColor3 = Theme.TextDim,
            TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Left,
        })
        return lbl
    end

    function Tab:CreateSection(title)
        local s = new("Frame", {
            Parent = page,
            Size = UDim2.new(1, 0, 0, 100),
            BackgroundColor3 = Theme.PanelDarker,
            BorderSizePixel = 0,
        })
        corner(s, 10)
        stroke(s, Theme.Border, 1, 0.7)
        new("TextLabel", {
            Parent = s,
            Position = UDim2.fromOffset(14, 8),
            Size = UDim2.new(1, -28, 0, 18),
            BackgroundTransparency = 1,
            Text = title or "Section",
            Font = Enum.Font.GothamSemibold,
            TextColor3 = Theme.TextDim,
            TextSize = 11,
            TextXAlignment = Enum.TextXAlignment.Left,
        })
        return s
    end

    return Tab
end

----------------------------------------------------------------
-- 4. TOGGLE CONTROLLER (Hide / Show)
----------------------------------------------------------------
local toggleGui = new("ScreenGui", {
    Name = "SwroyxToggle",
    IgnoreGuiInset = true,
    ResetOnSpawn = false,
    DisplayOrder = 9500,
})
safeParent(toggleGui)

local toggleBtn = new("TextButton", {
    Parent = toggleGui,
    AnchorPoint = Vector2.new(0, 0.5),
    Position = UDim2.new(0, 16, 0.5, 0),
    Size = UDim2.fromOffset(96, 32),
    BackgroundColor3 = Theme.AccentLight,
    BorderSizePixel = 0,
    Text = "[ Hide ]",
    Font = Enum.Font.GothamBold,
    TextColor3 = Color3.fromRGB(10, 22, 40),
    TextSize = 13,
    AutoButtonColor = false,
})
corner(toggleBtn, 8)
stroke(toggleBtn, Theme.Accent, 1, 0.4)

-- Make the toggle button draggable too (mobile-friendly)
do
    local dragging, dragStart, startPos
    toggleBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging  = true
            dragStart = input.Position
            startPos  = toggleBtn.Position
        end
    end)
    toggleBtn.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            toggleBtn.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end

local uiVisible = true
toggleBtn.MouseButton1Click:Connect(function()
    uiVisible = not uiVisible
    mainFrame.Visible = uiVisible
    toggleBtn.Text = uiVisible and "[ Hide ]" or "[ Show ]"
    tween(toggleBtn, 0.15,
        {BackgroundColor3 = uiVisible and Theme.AccentLight or Theme.Accent})
end)

----------------------------------------------------------------
-- 5. STARTUP SEQUENCE
----------------------------------------------------------------
mainFrame.Visible = false  -- hidden during intro
toggleGui.Enabled = false

PlayIntro(function()
    mainFrame.Visible = true
    toggleGui.Enabled = true
    ShowNotification("[ Thành công ]", 5)
end)

----------------------------------------------------------------
-- 6. EXPOSE LIBRARY GLOBALLY (for nested loadstring tabs)
----------------------------------------------------------------
-- Allow nested scripts to do:
--    local lib = getgenv().Swroyx
--    local tab = lib:CreateTab("My Tab")
--    tab:CreateButton("Hello", function() print("hi") end)
local env = (getgenv and getgenv()) or _G
env.Swroyx = Library
env.SwroyxNotify = ShowNotification

----------------------------------------------------------------
-- 7. DEFAULT TABS (demo / placeholder, replace via nested code)
----------------------------------------------------------------
local home = Library:CreateTab("Home")
home:CreateLabel("Welcome to Swroyx | Premium")
home:CreateToggle("Auto Farm",   false, function(v) print("AutoFarm:", v) end)
home:CreateToggle("ESP",         false, function(v) print("ESP:", v)      end)
home:CreateSlider("WalkSpeed", 16, 200, 16, function(v)
    local char = LocalPlayer.Character
    if char and char:FindFirstChildOfClass("Humanoid") then
        char:FindFirstChildOfClass("Humanoid").WalkSpeed = v
    end
end)
home:CreateDropdown("Mode", {"Normal", "Pro", "Premium"}, function(v)
    print("Mode:", v)
end)
home:CreateButton("Reset Character", function()
    local char = LocalPlayer.Character
    if char then char:BreakJoints() end
end)

local settings = Library:CreateTab("Settings")
settings:CreateLabel("UI Settings")
settings:CreateToggle("Notifications", true, function(v) print("Notify:", v) end)
settings:CreateToggle("Auto Save",    true, function(v) print("AutoSave:", v) end)
settings:CreateButton("Show Test Notification", function()
    ShowNotification("[ Thành công ]", 3)
end)

local info = Library:CreateTab("Info")
info:CreateLabel("Swroyx | Premium")
info:CreateLabel("Author: pro")
info:CreateLabel("Version: 1.0.0")
info:CreateLabel("Loaded successfully via loadstring.")

----------------------------------------------------------------
-- DONE
----------------------------------------------------------------
return Library
