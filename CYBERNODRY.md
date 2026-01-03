local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local player = Players.LocalPlayer

local function CreateUI()
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "CyberNoDry_NewJob"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.Parent = player:WaitForChild("PlayerGui")

    local MainFrame = Instance.new("Frame")
    MainFrame.Size = UDim2.new(0, 260, 0, 150)
    MainFrame.Position = UDim2.new(0.5, -130, 0.5, -75)
    MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
    MainFrame.Active = true
    MainFrame.Draggable = true 
    MainFrame.Parent = ScreenGui

    Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 10)
    local stroke = Instance.new("UIStroke", MainFrame)
    stroke.Thickness = 2
    stroke.Color = Color3.fromRGB(255, 100, 0)

    local Title = Instance.new("TextLabel")
    Title.Size = UDim2.new(1, 0, 0, 40)
    Title.Text = "Auto Job © CyberNoDry"
    Title.TextColor3 = Color3.fromRGB(255, 255, 255)
    Title.BackgroundTransparency = 1
    Title.Font = Enum.Font.GothamBold
    Title.TextSize = 14
    Title.Parent = MainFrame

    local JobBtn = Instance.new("TextButton")
    JobBtn.Size = UDim2.new(0.85, 0, 0, 45)
    JobBtn.Position = UDim2.new(0.075, 0, 0.4, 0)
    JobBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    JobBtn.Text = "Começar"
    JobBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    JobBtn.Font = Enum.Font.GothamBold
    JobBtn.TextSize = 14
    JobBtn.Parent = MainFrame
    Instance.new("UICorner", JobBtn)

    local active = false

    local function doJob()
        while active do
            pcall(function()
                local char = player.Character
                local root = char and char:FindFirstChild("HumanoidRootPart")
                local hum = char and char:FindFirstChild("Humanoid")
                
                if root and hum then
                    root.Velocity = Vector3.new(0, 0, 0)
                    root.RotVelocity = Vector3.new(0, 0, 0)
                    if hum.Sit then hum.Jump = true end

                    local mapa = Workspace:FindFirstChild("Mapa")
                    local dec = mapa and mapa:FindFirstChild("Decorações")
                    local ct = dec and dec:FindFirstChild("CaixasTrabalho")
                    local caixa = ct and ct:FindFirstChild("caixas")

                    if caixa then
                        root.CFrame = caixa.CFrame * CFrame.new(0, 0.5, 0)
                        task.wait(0.2)
                        for _, v in pairs(Workspace:GetDescendants()) do
                            if v:IsA("ProximityPrompt") and player:DistanceFromCharacter(v.Parent.Position) < 15 then
                                fireproximityprompt(v)
                            end
                        end
                    end

                    task.wait(0.3)

                    local scriptsFolder = Workspace:FindFirstChild("Scripts")
                    local bar = scriptsFolder and scriptsFolder:FindFirstChild("TrabalhoBar")

                    if bar then
                        local targetPos
                        if bar:IsA("BasePart") then
                            targetPos = bar.CFrame
                        else
                            local p = bar:FindFirstChildWhichIsA("BasePart", true)
                            if p then targetPos = p.CFrame end
                        end

                        if targetPos then
                            root.Velocity = Vector3.new(0, 0, 0)
                            root.CFrame = targetPos * CFrame.new(0, 0.5, 0)
                        end
                    end
                end
            end)
            task.wait(0.5)
        end
    end

    JobBtn.MouseButton1Click:Connect(function()
        active = not active
        JobBtn.Text = active and "Farmando..." or "Começar"
        JobBtn.BackgroundColor3 = active and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(30, 30, 30)
        if active then task.spawn(doJob) end
    end)

    local Close = Instance.new("TextButton")
    Close.Size = UDim2.new(0, 25, 0, 25)
    Close.Position = UDim2.new(1, -30, 0, 5)
    Close.Text = "X"
    Close.TextColor3 = Color3.fromRGB(255, 255, 255)
    Close.BackgroundTransparency = 1
    Close.Parent = MainFrame
    Close.MouseButton1Click:Connect(function() active = false ScreenGui:Destroy() end)

    local Min = Instance.new("TextButton")
    Min.Size = UDim2.new(0, 25, 0, 25)
    Min.Position = UDim2.new(1, -60, 0, 5)
    Min.Text = "-"
    Min.TextColor3 = Color3.fromRGB(255, 255, 255)
    Min.BackgroundTransparency = 1
    Min.Parent = MainFrame
    Min.MouseButton1Click:Connect(function()
        JobBtn.Visible = not JobBtn.Visible
        MainFrame.Size = JobBtn.Visible and UDim2.new(0, 260, 0, 150) or UDim2.new(0, 260, 0, 40)
    end)
end

CreateUI()---Direitos autorais CyberNoDry
