local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Luiz Hub 👑",
   Icon = nil, 
   LoadingTitle = "LUIZ HUB EXECUTO ⚙️",
   LoadingSubtitle = "Bem-vindo - Mobile Edition",
   Theme = "Amethyst", 
   ToggleUIKeybind = "K",
   ConfigurationSaving = { Enabled = false },
   KeySystem = false 
})

local MainTab = Window:CreateTab("Principal", 4483362458)
local VisualsTab = Window:CreateTab("Visuals", 4483362458)
local CombatTab = Window:CreateTab("Combate", 4483362458)

-- --- VARIÁVEIS ---
local RunService = game:GetService("RunService")
local player = game.Players.LocalPlayer
_G.NoclipAtivo = false
local noclipConnection = nil
_G.AuraPropulsao = 550
_G.AuraAltura = 35
_G.HitboxSize = 2
_G.HitboxEnabled = false

-- --- SEÇÃO PRINCIPAL ---

-- NOCLIP CONSERTADO (LÓGICA QUE VOCÊ MANDOU)
MainTab:CreateToggle({
   Name = "Atravessar Paredes (Noclip)",
   CurrentValue = false,
   Callback = function(Value)
      _G.NoclipAtivo = Value
      if _G.NoclipAtivo then
         noclipConnection = RunService.Stepped:Connect(function()
            if player.Character then
               for _, part in pairs(player.Character:GetDescendants()) do
                  if part:IsA("BasePart") then
                     part.CanCollide = false
                  end
               end
            end
         end)
      else
         if noclipConnection then noclipConnection:Disconnect() end
         if player.Character then
            for _, part in pairs(player.Character:GetDescendants()) do
               if part:IsA("BasePart") then part.CanCollide = true end
            end
         end
      end
   end,
})

-- FLY (VOO) QUE ESTAVA FALTANDO
local Flying = false
MainTab:CreateToggle({
   Name = "Voar (Fly Analógico)",
   CurrentValue = false,
   Callback = function(Value)
      Flying = Value
      local char = player.Character or player.CharacterAdded:Wait()
      local root = char:WaitForChild("HumanoidRootPart")
      local hum = char:WaitForChild("Humanoid")

      if Flying then
         local bv = Instance.new("BodyVelocity", root)
         local bg = Instance.new("BodyGyro", root)
         bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
         bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)

         task.spawn(function()
            while Flying and char and root do
               if hum.MoveDirection.Magnitude > 0 then
                  bv.Velocity = workspace.CurrentCamera.CFrame.LookVector * 100
               else
                  bv.Velocity = Vector3.new(0, 0.1, 0)
               end
               bg.CFrame = workspace.CurrentCamera.CFrame
               task.wait()
            end
            if bv then bv:Destroy() end
            if bg then bg:Destroy() end
         end)
      end
   end,
})

MainTab:CreateButton({
   Name = "💀 Auto Kill (Morrer)",
   Callback = function()
      if player.Character and player.Character:FindFirstChild("Humanoid") then
         player.Character.Humanoid.Health = 0
      end
   end,
})

MainTab:CreateSlider({
   Name = "Velocidade (Speed)",
   Range = {16, 500},
   Increment = 1,
   Suffix = " Speed",
   CurrentValue = 16,
   Callback = function(Value)
      if player.Character and player.Character:FindFirstChild("Humanoid") then
         player.Character.Humanoid.WalkSpeed = Value
      end
   end,
})

MainTab:CreateSlider({
   Name = "Altura do Pulo (Jump)",
   Range = {50, 500},
   Increment = 1,
   Suffix = " Power",
   CurrentValue = 50,
   Callback = function(Value)
      if player.Character and player.Character:FindFirstChild("Humanoid") then
         player.Character.Humanoid.UseJumpPower = true
         player.Character.Humanoid.JumpPower = Value
      end
   end,
})

-- --- COMBATE (KILL AURA ORIGINAL) ---
local SlapAuraActive = false
CombatTab:CreateToggle({
   Name = "Kill Aura Ativar",
   CurrentValue = false,
   Callback = function(Value)
      SlapAuraActive = Value
      task.spawn(function()
         while SlapAuraActive do
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
               for _, v in pairs(game.Players:GetPlayers()) do
                  if v ~= player and v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
                     local targetRoot = v.Character.HumanoidRootPart
                     local dist = (player.Character.HumanoidRootPart.Position - targetRoot.Position).Magnitude
                     if dist < 25 then
                        local tool = player.Character:FindFirstChildOfClass("Tool")
                        if tool then 
                           tool:Activate() 
                           local dir = (targetRoot.Position - player.Character.HumanoidRootPart.Position).Unit
                           targetRoot.Velocity = (dir * _G.AuraPropulsao) + Vector3.new(0, _G.AuraAltura, 0) 
                        end
                     end
                  end
               end
            end
            task.wait(0.1)
         end
      end)
   end,
})

CombatTab:CreateSection("Expansor de Hitbox")
CombatTab:CreateToggle({
   Name = "Ativar Hitbox Gigante",
   CurrentValue = false,
   Callback = function(Value) _G.HitboxEnabled = Value end,
})

CombatTab:CreateSlider({
   Name = "Tamanho da Hitbox",
   Range = {2, 30},
   Increment = 1,
   CurrentValue = 2,
   Callback = function(Value) _G.HitboxSize = Value end,
})

-- Loop da Hitbox
task.spawn(function()
   while true do
      if _G.HitboxEnabled then
         for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
               p.Character.HumanoidRootPart.Size = Vector3.new(_G.HitboxSize, _G.HitboxSize, _G.HitboxSize)
               p.Character.HumanoidRootPart.Transparency = 0.7
               p.Character.HumanoidRootPart.Color = Color3.fromRGB(0, 255, 0)
               p.Character.HumanoidRootPart.CanCollide = false
            end
         end
      else
         for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= player and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
               p.Character.HumanoidRootPart.Size = Vector3.new(2, 2, 1)
               p.Character.HumanoidRootPart.Transparency = 1
            end
         end
      end
      task.wait(1)
   end
end)

-- --- VISUAL ESP MASTER ---
_G.ESP_Enabled = false
local Camera = workspace.CurrentCamera
local function CriarESP(plr)
    local Box = Drawing.new("Square")
    Box.Visible = false; Box.Color = Color3.fromRGB(255, 0, 0); Box.Thickness = 1.5; Box.Transparency = 1; Box.Filled = false
    local Name = Drawing.new("Text")
    Name.Visible = false; Name.Color = Color3.fromRGB(255, 0, 0); Name.Size = 14; Name.Center = true; Name.Outline = true

    RunService.RenderStepped:Connect(function()
        if _G.ESP_Enabled and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") and plr.Parent ~= nil then
            local Root = plr.Character.HumanoidRootPart
            local Pos, OnScreen = Camera:WorldToViewportPoint(Root.Position)
            if OnScreen then
                local SizeY = (Camera:WorldToViewportPoint(Root.CFrame * CFrame.new(0, 3, 0).p).Y - Camera:WorldToViewportPoint(Root.CFrame * CFrame.new(0, -3.5, 0).p).Y)
                local SizeX = SizeY / 1.5
                Box.Size = Vector2.new(SizeX, SizeY); Box.Position = Vector2.new(Pos.X - SizeX / 2, Pos.Y - SizeY / 2); Box.Visible = true
                Name.Text = plr.DisplayName; Name.Position = Vector2.new(Pos.X, (Pos.Y - SizeY / 2) - 15); Name.Visible = true
            else Box.Visible = false; Name.Visible = false end
        else Box.Visible = false; Name.Visible = false end
    end)
end

for _, p in pairs(game.Players:GetPlayers()) do if p ~= player then CriarESP(p) end end
game.Players.PlayerAdded:Connect(function(p) if p ~= player then CriarESP(p) end end)

VisualsTab:CreateToggle({
   Name = "Ativar ESP Master (Vermelho)",
   CurrentValue = false,
   Callback = function(Value) _G.ESP_Enabled = Value end,
})

Rayfield:LoadConfiguration()
