--// Interface simples
local ScreenGui = Instance.new("ScreenGui", game.Players.LocalPlayer:WaitForChild("PlayerGui"))
local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 200, 0, 200)
Frame.Position = UDim2.new(0, 20, 0, 100)
Frame.BackgroundColor3 = Color3.fromRGB(30,30,30)

local SpeedButton = Instance.new("TextButton", Frame)
SpeedButton.Size = UDim2.new(1,0,0,50)
SpeedButton.Position = UDim2.new(0,0,0,0)
SpeedButton.Text = "Velocidade +"
SpeedButton.BackgroundColor3 = Color3.fromRGB(60,60,60)

local JumpButton = Instance.new("TextButton", Frame)
JumpButton.Size = UDim2.new(1,0,0,50)
JumpButton.Position = UDim2.new(0,0,0,60)
JumpButton.Text = "Pulo Alto"
JumpButton.BackgroundColor3 = Color3.fromRGB(60,60,60)

local FlyButton = Instance.new("TextButton", Frame)
FlyButton.Size = UDim2.new(1,0,0,50)
FlyButton.Position = UDim2.new(0,0,0,120)
FlyButton.Text = "Ativar Voo"
FlyButton.BackgroundColor3 = Color3.fromRGB(60,60,60)

--// Variáveis
local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local hum = char:WaitForChild("Humanoid")

local flying = false
local speed = 16

--// Botão: Aumentar velocidade
SpeedButton.MouseButton1Click:Connect(function()
	speed = speed + 10
	hum.WalkSpeed = speed
	SpeedButton.Text = "Velocidade: "..speed
end)

--// Botão: Pulo alto
JumpButton.MouseButton1Click:Connect(function()
	hum.JumpPower = 120
	JumpButton.Text = "Pulo: 120"
end)

--// Sistema de voo
local UIS = game:GetService("UserInputService")
local FlySpeed = 2
local bodyGyro, bodyVel

local function activateFly()
	flying = true
	
	bodyGyro = Instance.new("BodyGyro")
	bodyGyro.P = 9e4
	bodyGyro.Parent = char:WaitForChild("HumanoidRootPart")
	
	bodyVel = Instance.new("BodyVelocity")
	bodyVel.MaxForce = Vector3.new(9e9, 9e9, 9e9)
	bodyVel.Parent = char:WaitForChild("HumanoidRootPart")
end

local function deactivateFly()
	flying = false
	
	if bodyGyro then bodyGyro:Destroy() end
	if bodyVel then bodyVel:Destroy() end
end

FlyButton.MouseButton1Click:Connect(function()
	if flying then
		deactivateFly()
		FlyButton.Text = "Ativar Voo"
	else
		activateFly()
		FlyButton.Text = "Desativar Voo"
	end
end)

-- Movimento do voo
game:GetService("RunService").RenderStepped:Connect(function()
	if flying then
		local moveDir = hum.MoveDirection
		bodyVel.Velocity = moveDir * 50
		
		-- olhar na direção da câmera
		bodyGyro.CFrame = workspace.CurrentCamera.CFrame
	end
end)
