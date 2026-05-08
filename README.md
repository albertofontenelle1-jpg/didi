-- Script Local para Roblox Fruits (Coloque em StarterGui ou em um ScreenGui)

local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- Configuração dos baús e posições
local chests = {
    {
        name = "Baú 1 - Starter Island",
        position = Vector3.new(-100, 10, 50),  -- Altere para posição real
        teleportTo = 2,  -- Índice do próximo baú
        buttonName = "Ir para Baú 2"
    },
    {
        name = "Baú 2 - Middle Island", 
        position = Vector3.new(100, 10, -50), -- Altere para posição real
        teleportTo = 3,
        buttonName = "Ir para Baú 3"
    },
    {
        name = "Baú 3 - Final Island",
        position = Vector3.new(0, 10, 200),   -- Altere para posição real
        teleportTo = 1,  -- Volta para o primeiro
        buttonName = "Voltar ao Baú 1"
    }
}

-- Função para criar botão
local function createTeleportButton(chestIndex)
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "TeleportGui_"..chestIndex
    screenGui.Parent = player.PlayerGui
    
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 200, 0, 50)
    frame.Position = UDim2.new(0.5, -100, 0.8, 0)
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    frame.BorderSizePixel = 2
    frame.Parent = screenGui
    
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -20, 1, -10)
    button.Position = UDim2.new(0, 10, 0, 5)
    button.Text = chests[chestIndex].buttonName
    button.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Parent = frame
    
    local closeButton = Instance.new("TextButton")
    closeButton.Size = UDim2.new(0, 20, 0, 20)
    closeButton.Position = UDim2.new(1, -25, 0, 5)
    closeButton.Text = "X"
    closeButton.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeButton.Parent = frame
    
    return screenGui, button, closeButton
end

-- Função para teletransporte
local function teleportToChest(chestIndex)
    local chest = chests[chestIndex]
    if not chest then return end
    
    -- Atualiza o personagem (caso tenha ressuscitado)
    local currentChar = player.Character
    if not currentChar then
        player.CharacterAdded:Wait()
        currentChar = player.Character
    end
    
    local rootPart = currentChar:FindFirstChild("HumanoidRootPart")
    if rootPart then
        rootPart.CFrame = CFrame.new(chest.position)
    end
end

-- Função principal para cada baú
for i = 1, #chests do
    local gui, teleportButton, closeButton = createTeleportButton(i)
    
    -- Mostrar/esconder GUI quando próximo ao baú
    local chestPart = Instance.new("Part")
    chestPart.Size = Vector3.new(5, 5, 5)
    chestPart.Position = chests[i].position
    chestPart.Anchored = true
    chestPart.CanCollide = false
    chestPart.Transparency = 0.8
    chestPart.BrickColor = BrickColor.new("Bright yellow")
    chestPart.Parent = workspace
    chestPart.Name = "TeleportChest_"..i
    
    -- Efeito visual no baú
    local pointLight = Instance.new("PointLight")
    pointLight.Color = Color3.fromRGB(255, 255, 0)
    pointLight.Range = 15
    pointLight.Brightness = 2
    pointLight.Parent = chestPart
    
    -- Controle de visibilidade do botão
    local function updateButtonVisibility()
        if not player.Character then return end
        local rootPart = player.Character:FindFirstChild("HumanoidRootPart")
        if rootPart then
            local distance = (rootPart.Position - chests[i].position).Magnitude
            gui.Enabled = (distance <= 15)
        end
    end
    
    -- Teleportar ao clicar
    teleportButton.MouseButton1Click:Connect(function()
        local nextChestIndex = chests[i].teleportTo
        teleportToChest(nextChestIndex)
    end)
    
    -- Fechar GUI
    closeButton.MouseButton1Click:Connect(function()
        gui.Enabled = false
        wait(5)  -- Reativa após 5 segundos
        gui.Enabled = true
    end)
    
    -- Loop de verificação de distância
    spawn(function()
        while true do
            wait(0.5)
            updateButtonVisibility()
        end
    end)
end

-- Sistema de notificação
local function sendNotification(title, text)
    -- Criar GUI simples de notificação
    local notifGui = Instance.new("ScreenGui")
    notifGui.Parent = player.PlayerGui
    
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 300, 0, 60)
    frame.Position = UDim2.new(0.5, -150, 0.1, 0)
    frame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    frame.BackgroundTransparency = 0.3
    frame.Parent = notifGui
    
    local titleLabel = Instance.new("TextLabel")
    titleLabel.Size = UDim2.new(1, 0, 0.4, 0)
    titleLabel.Position = UDim2.new(0, 0, 0, 0)
    titleLabel.Text = title
    titleLabel.TextColor3 = Color3.fromRGB(255, 255, 0)
    titleLabel.BackgroundTransparency = 1
    titleLabel.Parent = frame
    
    local textLabel = Instance.new("TextLabel")
    textLabel.Size = UDim2.new(1, 0, 0.6, 0)
    textLabel.Position = UDim2.new(0, 0, 0.4, 0)
    textLabel.Text = text
    textLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    textLabel.BackgroundTransparency = 1
    textLabel.Parent = frame
    
    -- Animação fade out
    wait(3)
    for i = 1, 10 do
        frame.BackgroundTransparency = frame.BackgroundTransparency + 0.1
        titleLabel.TextTransparency = titleLabel.TextTransparency + 0.1
        textLabel.TextTransparency = textLabel.TextTransparency + 0.1
        wait(0.1)
    end
    notifGui:Destroy()
end

print("Sistema de teletransporte entre baús carregado!")
sendNotification("Sistema Ativado", "Aproxime-se dos baús amarelos para ver os botões de teleporte!")
