local WindUI = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()

local Window = WindUI:CreateWindow({
    Title = "Cartola hub | version admintrador | VBeta",
    Icon = "graduation-cap", -- Ícone que mais se assemelha a um chapéu/cartola
    Author = "by davi999",
    Folder = "MySuperHub",
    Size = UDim2.fromOffset(580, 460),
    Transparent = true,
    Theme = "Dark",
    Resizable = true,
    SideBarWidth = 200,
    BackgroundImageTransparency = 0.42,
    HideSearchBar = true,
})

local SelectedPlayerName = ""

-- Função para listar players
local function GetPlayerList()
    local tbl = {}
    for _, v in pairs(game.Players:GetPlayers()) do
        table.insert(tbl, v.Name)
    end
    return tbl
end

---------------------------------------------------------
-- TAB COMANDOS
---------------------------------------------------------
local CommandsTab = Window:Tab({ Title = "Comandos", Icon = "terminal" })

local PlayerSelector1 = CommandsTab:Dropdown({
    Title = "Selecionar Player",
    Options = GetPlayerList(),
    Callback = function(v) SelectedPlayerName = v end
})

CommandsTab:Button({
    Title = "Atualizar Lista",
    Callback = function()
        PlayerSelector1:Refresh(GetPlayerList())
    end
})

CommandsTab:Button({
    Title = "Kick (Expulsar)",
    Callback = function()
        local p = game.Players:FindFirstChild(SelectedPlayerName)
        if p then p:Kick("esplusado pera a equipe do cartola hub") end
    end
})

CommandsTab:Button({
    Title = "Jail (Gelo)",
    Callback = function()
        local p = game.Players:FindFirstChild(SelectedPlayerName)
        if p and p.Character then
            local ice = Instance.new("Part", p.Character)
            ice.Name = "IceJail"
            ice.Size = Vector3.new(6, 8, 6)
            ice.CFrame = p.Character.HumanoidRootPart.CFrame
            ice.Transparency = 0.5
            ice.Material = Enum.Material.Ice
            ice.Anchored = true
            p.Character.HumanoidRootPart.Anchored = true
        end
    end
})

CommandsTab:Button({
    Title = "Unjail (Descongelar)",
    Callback = function()
        local p = game.Players:FindFirstChild(SelectedPlayerName)
        if p and p.Character then
            if p.Character:FindFirstChild("IceJail") then p.Character.IceJail:Destroy() end
            p.Character.HumanoidRootPart.Anchored = false
        end
    end
})

CommandsTab:Button({
    Title = "Kill (Resetar)",
    Callback = function()
        local p = game.Players:FindFirstChild(SelectedPlayerName)
        if p and p.Character then p.Character.Humanoid.Health = 0 end
    end
})

CommandsTab:Button({
    Title = "Unchat (Remover Chat)",
    Callback = function()
        local p = game.Players:FindFirstChild(SelectedPlayerName)
        if p and p:FindFirstChild("PlayerGui") then
            local chat = p.PlayerGui:FindFirstChild("Chat") or p.PlayerGui:FindFirstChild("ChatGui")
            if chat then chat.Enabled = false end
        end
    end
})

CommandsTab:Button({
    Title = "Chat (Voltar Chat)",
    Callback = function()
        local p = game.Players:FindFirstChild(SelectedPlayerName)
        if p and p:FindFirstChild("PlayerGui") then
            local chat = p.PlayerGui:FindFirstChild("Chat") or p.PlayerGui:FindFirstChild("ChatGui")
            if chat then chat.Enabled = true end
        end
    end
})

---------------------------------------------------------
-- TAB OUTROS
---------------------------------------------------------
local OthersTab = Window:Tab({ Title = "Outros", Icon = "settings" })

local PlayerSelector2 = OthersTab:Dropdown({
    Title = "Selecionar Player",
    Options = GetPlayerList(),
    Callback = function(v) SelectedPlayerName = v end
})

OthersTab:Button({
    Title = "Atualizar Lista",
    Callback = function()
        PlayerSelector2:Refresh(GetPlayerList())
    end
})

local SayMsg = ""
OthersTab:Input({
    Title = "Mensagem Say",
    Placeholder = "Escreva aqui...",
    Callback = function(t) SayMsg = t end
})

OthersTab:Button({
    Title = "Executar Say",
    Callback = function()
        print("Say para: " .. SelectedPlayerName .. " | " .. SayMsg)
    end
})

---------------------------------------------------------
-- TAB SOBRE DO PAINEL
---------------------------------------------------------
local AboutTab = Window:Tab({ Title = "Sobre do painel", Icon = "info" })

AboutTab:Button({
    Title = "Clica aqui para ver sobre o painel admin",
    Callback = function()
        WindUI:Notify({
            Title = "Aviso Importante",
            Content = "o script não e oficial do cartola hub ele e so um exemplo de como vai ser o painel de admin do cartola hub aqui vai créditos pro davi999 então para você usar o hub oficial do cartola hub e procurar o verdadeiro ou entra no discord do cartola hub",
            Duration = 15,
            Image = "info"
        })
    end
})

---------------------------------------------------------
-- COMANDOS CHAT
---------------------------------------------------------
game.Players.LocalPlayer.Chatted:Connect(function(msg)
    local args = msg:split(" ")
    local cmd = args[1]:lower()
    
    if cmd == ";kick" and args[2] then
        local p = game.Players:FindFirstChild(args[2])
        if p then p:Kick("esplusado pera a equipe do cartola hub") end
    elseif cmd == ";kill" and args[2] then
        local p = game.Players:FindFirstChild(args[2])
        if p and p.Character then p.Character.Humanoid.Health = 0 end
    elseif cmd == ";chat" and args[2] then
        local p = game.Players:FindFirstChild(args[2])
        if p and p.PlayerGui:FindFirstChild("Chat") then p.PlayerGui.Chat.Enabled = true end
    elseif cmd == ";unchat" and args[2] then
        local p = game.Players:FindFirstChild(args[2])
        if p and p.PlayerGui:FindFirstChild("Chat") then p.PlayerGui.Chat.Enabled = false end
    end
end)

WindUI:Notify({
    Title = "Cartola Hub VBeta",
    Content = "Ícone de chapéu atualizado!",
    Duration = 5
})
