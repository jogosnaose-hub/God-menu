-- MODO GOD - DELTA EXECUTOR
-- Fuja do Tsunami para Brainrots

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local GodMode = true -- true = ligado | false = desligado

-- Função para aplicar God Mode
local function applyGod(character)
	local humanoid = character:WaitForChild("Humanoid")

	-- Vida infinita
	humanoid.MaxHealth = math.huge
	humanoid.Health = math.huge

	-- Impede morte
	humanoid.HealthChanged:Connect(function()
		if GodMode and humanoid.Health < humanoid.MaxHealth then
			humanoid.Health = humanoid.MaxHealth
		end
	end)
end

-- Quando spawnar
if player.Character then
	applyGod(player.Character)
end

player.CharacterAdded:Connect(function(char)
	task.wait(0.5)
	if GodMode then
		applyGod(char)
	end
end)

-- Proteção constante (contra kill instantâneo do tsunami)
RunService.Heartbeat:Connect(function()
	if GodMode and player.Character and player.Character:FindFirstChild("Humanoid") then
		local hum = player.Character.Humanoid
		if hum.Health <= 0 then
			hum.Health = hum.MaxHealth
		end
	end
end)

-- COMANDO NO CHAT PARA LIGAR/DESLIGAR
player.Chatted:Connect(function(msg)
	msg = msg:lower()

	if msg == "!god on" then
		GodMode = true
		if player.Character then
			applyGod(player.Character)
		end
		warn("🛡️ GOD MODE ATIVADO")

	elseif msg == "!god off" then
		GodMode = false
		warn("❌ GOD MODE DESATIVADO")
	end
end)
