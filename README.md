local NOME, KEY = "B2 AI GPT", "IAB2KEY"
local LINK = "https://rekonise.com/key-ia-b2-system-0losx"
local LOAD = 'loadstring(game:HttpGet("https://pastebin.com/raw/LtmQxaY2"))()'

local G = (getgenv and getgenv()) or _G
if G.B2KeyGUI then pcall(function() G.B2KeyGUI:Destroy() end) end
if not game:IsLoaded() then game.Loaded:Wait() end

local TS = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local player = game:GetService("Players").LocalPlayer

local F = Color3.fromRGB(24, 24, 32)
local CP = Color3.fromRGB(38, 38, 50)
local D = Color3.fromRGB(90, 120, 255)
local T = Color3.fromRGB(235, 235, 245)

local function pai()
	if gethui then
		local ok, h = pcall(gethui)
		if ok and h then return h end
	end
	local ok, cg = pcall(function() return game:GetService("CoreGui") end)
	if ok and cg then return cg end
	return player:WaitForChild("PlayerGui")
end

local gui = Instance.new("ScreenGui")
gui.Name = "PainelB2Key"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 999
gui.Parent = pai()
G.B2KeyGUI = gui

local function N(c, p, par)
	local o = Instance.new(c)
	for k, v in pairs(p) do o[k] = v end
	o.Parent = par
	return o
end
local function R(o, r) N("UICorner", {CornerRadius = UDim.new(0, r)}, o) end

local function erro(e)
	warn("[B2] ERRO:", e)
	N("TextLabel", {Size = UDim2.new(1, -40, 0, 120), Position = UDim2.fromOffset(20, 20),
		BackgroundColor3 = Color3.fromRGB(70, 0, 0), TextColor3 = Color3.new(1, 1, 1),
		TextWrapped = true, TextSize = 12, Font = Enum.Font.Code, Text = tostring(e), ZIndex = 100}, gui)
end

local function seguro(f)
	return function(...)
		local ok, e = pcall(f, ...)
		if not ok then erro(e) end
	end
end

local function copiar(t)
	local f = setclipboard or toclipboard
	if f then return (pcall(f, t)) end
	return false
end

local atual, pw, ph, aberto = nil, 0, 0, false

local function painel(w, h, titulo)
	local p = N("Frame", {AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5),
		Size = UDim2.new(), BackgroundColor3 = F, BorderSizePixel = 0, ClipsDescendants = true}, gui)
	R(p, 12)
	local barra = N("TextLabel", {Size = UDim2.new(1, 0, 0, 32), BackgroundTransparency = 1,
		Text = titulo, Font = Enum.Font.GothamBold, TextSize = 15, TextColor3 = T}, p)
	local arr, ini, pos
	barra.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			arr, ini, pos = true, i.Position, p.Position
			i.Changed:Connect(function()
				if i.UserInputState == Enum.UserInputState.End then arr = false end
			end)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if arr and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
			local d = i.Position - ini
			p.Position = UDim2.new(pos.X.Scale, pos.X.Offset + d.X, pos.Y.Scale, pos.Y.Offset + d.Y)
		end
	end)
	atual, pw, ph, aberto = p, w, h, true
	TS:Create(p, TweenInfo.new(.45, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
		{Size = UDim2.fromOffset(w, h)}):Play()
	return p
end

local function sumir(p)
	local t = TS:Create(p, TweenInfo.new(.35, Enum.EasingStyle.Back, Enum.EasingDirection.In),
		{Size = UDim2.new()})
	t:Play()
	t.Completed:Wait()
	p:Destroy()
end

local function pontos(f)
	local ativo = true
	for i = 1, 3 do
		local x = 14 + (i - 1) * 14
		local d = N("Frame", {Size = UDim2.fromOffset(7, 7), AnchorPoint = Vector2.new(.5, .5),
			Position = UDim2.new(0, x, .5, 0), BackgroundColor3 = T, BackgroundTransparency = .5,
			BorderSizePixel = 0, ZIndex = 4}, f)
		R(d, 4)
		task.spawn(function()
			task.wait((i - 1) * .15)
			while ativo and d.Parent do
				TS:Create(d, TweenInfo.new(.25), {Position = UDim2.new(0, x, .5, -5), BackgroundTransparency = 0}):Play()
				task.wait(.25)
				TS:Create(d, TweenInfo.new(.25), {Position = UDim2.new(0, x, .5, 0), BackgroundTransparency = .5}):Play()
				task.wait(.55)
			end
		end)
	end
	return function() ativo = false end
end

local function alternar()
	local p = atual
	if not p or not p.Parent then return end
	aberto = not aberto
	if aberto then
		p.Visible = true
		TS:Create(p, TweenInfo.new(.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
			{Size = UDim2.fromOffset(pw, ph)}):Play()
	else
		local t = TS:Create(p, TweenInfo.new(.3, Enum.EasingStyle.Back, Enum.EasingDirection.In),
			{Size = UDim2.new()})
		t:Play()
		t.Completed:Connect(function() if not aberto then p.Visible = false end end)
	end
end

local function bola()
	local TAM = 56
	local b = N("ImageButton", {Size = UDim2.fromOffset(TAM, TAM), AnchorPoint = Vector2.new(.5, .5),
		Position = UDim2.new(1, -50, .5, 0), BackgroundColor3 = CP,
		Image = "rbxthumb://type=AvatarHeadShot&id=" .. player.UserId .. "&w=150&h=150",
		ScaleType = Enum.ScaleType.Crop, AutoButtonColor = false, ZIndex = 10}, gui)
	R(b, 100)
	N("UIStroke", {Color = D, Thickness = 2}, b)
	local arr, ini, pos, moveu = false, nil, nil, false
	b.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			arr, ini, pos, moveu = true, i.Position, b.Position, false
			i.Changed:Connect(function()
				if i.UserInputState == Enum.UserInputState.End then arr = false end
			end)
		end
	end)
	UIS.InputChanged:Connect(function(i)
		if arr and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
			local d = i.Position - ini
			if d.Magnitude > 15 then moveu = true end
			if moveu then
				b.Position = UDim2.new(pos.X.Scale, pos.X.Offset + d.X, pos.Y.Scale, pos.Y.Offset + d.Y)
			end
		end
	end)
	b.Activated:Connect(seguro(function()
		if moveu then return end
		TS:Create(b, TweenInfo.new(.08), {Size = UDim2.fromOffset(TAM - 8, TAM - 8)}):Play()
		task.delay(.08, function()
			TS:Create(b, TweenInfo.new(.2, Enum.EasingStyle.Back), {Size = UDim2.fromOffset(TAM, TAM)}):Play()
		end)
		alternar()
	end))
end

-- ===== NOVO PAINEL: script sem key =====
local function telaLoad()
	local p = painel(300, 270, "Script sem key")

	N("TextLabel", {Position = UDim2.fromOffset(12, 38), Size = UDim2.new(1, -24, 0, 30),
		BackgroundTransparency = 1, Text = "Key liberada ✓  Copie o script abaixo e execute:",
		TextWrapped = true, Font = Enum.Font.GothamBold, TextSize = 12,
		TextColor3 = Color3.fromRGB(110, 210, 140)}, p)

	local caixa = N("TextBox", {Position = UDim2.fromOffset(12, 72), Size = UDim2.new(1, -24, 0, 56),
		BackgroundColor3 = CP, BorderSizePixel = 0, Text = LOAD, TextEditable = false,
		ClearTextOnFocus = false, TextWrapped = true, Font = Enum.Font.Code, TextSize = 11,
		TextColor3 = Color3.fromRGB(150, 175, 255)}, p)
	R(caixa, 7)

	local bc = N("TextButton", {Position = UDim2.fromOffset(12, 136), Size = UDim2.new(1, -24, 0, 34),
		BackgroundColor3 = D, BorderSizePixel = 0, Text = "Copiar script", Font = Enum.Font.GothamBold,
		TextSize = 14, TextColor3 = Color3.new(1, 1, 1)}, p)
	R(bc, 9)
	bc.MouseButton1Click:Connect(seguro(function()
		if copiar(LOAD) then
			bc.Text = "Copiado ✓"
			bc.BackgroundColor3 = Color3.fromRGB(70, 190, 110)
		else
			bc.Text = "Copie à mão na caixa"
		end
		task.delay(1.5, function()
			bc.Text = "Copiar script"
			bc.BackgroundColor3 = D
		end)
	end))

	N("TextLabel", {Position = UDim2.fromOffset(12, 178), Size = UDim2.new(1, -24, 0, 84),
		BackgroundColor3 = Color3.fromRGB(60, 45, 15), BorderSizePixel = 0,
		Text = "⚠ Aviso: se você salvou este script com key, exclua-o e use o que você copiou acima. Esse é o script SEM key. Depois de copiar, é só executar.",
		TextWrapped = true, Font = Enum.Font.Gotham, TextSize = 11,
		TextColor3 = Color3.fromRGB(255, 215, 120)}, p)
	local av = p:GetChildren()[#p:GetChildren()]
	R(av, 8)
end

-- ===== KEY =====
local function telaKey()
	local p = painel(300, 240, NOME)

	local lb = N("TextBox", {Position = UDim2.fromOffset(12, 40), Size = UDim2.new(1, -24, 0, 28),
		BackgroundColor3 = CP, BorderSizePixel = 0, Text = LINK, TextEditable = false,
		ClearTextOnFocus = false, Font = Enum.Font.Gotham, TextSize = 11,
		TextColor3 = Color3.fromRGB(150, 175, 255)}, p)
	R(lb, 7)

	local cl = N("TextButton", {Position = UDim2.fromOffset(12, 73), Size = UDim2.fromOffset(90, 20),
		BackgroundColor3 = CP, BorderSizePixel = 0, Text = "Copiar link", Font = Enum.Font.GothamBold,
		TextSize = 11, TextColor3 = T}, p)
	R(cl, 6)
	cl.MouseButton1Click:Connect(seguro(function()
		cl.Text = copiar(LINK) and "Copiado!" or "Copie à mão"
		task.delay(1.2, function() cl.Text = "Copiar link" end)
	end))

	N("TextLabel", {Position = UDim2.fromOffset(12, 100), Size = UDim2.new(1, -24, 0, 22),
		BackgroundTransparency = 1, Text = "Sistema de Key", Font = Enum.Font.GothamBold,
		TextSize = 16, TextColor3 = T}, p)

	local campo = N("TextBox", {Position = UDim2.fromOffset(12, 128), Size = UDim2.new(1, -24, 0, 32),
		BackgroundColor3 = CP, BorderSizePixel = 0, PlaceholderText = "Cole a key aqui",
		PlaceholderColor3 = Color3.fromRGB(120, 120, 140), Text = "", ClearTextOnFocus = false,
		Font = Enum.Font.Gotham, TextSize = 13, TextColor3 = T}, p)
	R(campo, 7)

	local status = N("TextLabel", {Position = UDim2.fromOffset(12, 164), Size = UDim2.new(1, -24, 0, 16),
		BackgroundTransparency = 1, Text = "", Font = Enum.Font.Gotham, TextSize = 11,
		TextColor3 = Color3.fromRGB(255, 110, 110)}, p)

	local pf = N("Frame", {AnchorPoint = Vector2.new(.5, 0), Position = UDim2.new(.5, 0, 0, 162),
		Size = UDim2.fromOffset(56, 22), BackgroundTransparency = 1, Visible = false}, p)

	local cont = N("TextButton", {AnchorPoint = Vector2.new(.5, 1), Position = UDim2.new(.5, 0, 1, -12),
		Size = UDim2.new(1, -24, 0, 34), BackgroundColor3 = D, BorderSizePixel = 0, Text = "Continuar",
		Font = Enum.Font.GothamBold, TextSize = 14, TextColor3 = Color3.new(1, 1, 1), AutoButtonColor = false}, p)
	R(cont, 9)

	local ocupado = false
	cont.MouseButton1Click:Connect(seguro(function()
		if ocupado then return end
		local k = campo.Text:gsub("%s", "")
		if k == "" then
			status.Text = "Cole a key primeiro."
			return
		end
		ocupado = true
		status.Text = ""
		TS:Create(cont, TweenInfo.new(.1), {Size = UDim2.new(1, -36, 0, 30)}):Play()
		task.wait(.1)
		TS:Create(cont, TweenInfo.new(.2, Enum.EasingStyle.Back), {Size = UDim2.new(1, -24, 0, 34)}):Play()

		pf.Visible = true
		local parar = pontos(pf)
		task.wait(1.5)
		parar()
		pf.Visible = false

		if k:upper() ~= KEY then
			status.Text = "Key incorreta. Tente de novo."
			ocupado = false
			return
		end
		cont.Text = "Liberado ✓"
		cont.BackgroundColor3 = Color3.fromRGB(70, 190, 110)
		task.wait(.6)
		sumir(p)
		telaLoad()
	end))
end

seguro(bola)()
seguro(telaKey)()
print("[B2] Script com key carregado")
