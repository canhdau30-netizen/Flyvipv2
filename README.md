local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = game.CoreGui
ScreenGui.Name = "DeltaFly_Minimalist"
ScreenGui.ResetOnSpawn = false

-- 1. Main Frame (Menu chính)
local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 250, 0, 180)
MainFrame.Position = UDim2.new(0.3, 0, 0.3, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Active = true
MainFrame.Draggable = true
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)

-- 2. Mini Button (Hình vuông thu nhỏ)
local MiniButton = Instance.new("TextButton", ScreenGui)
MiniButton.Size = UDim2.new(0, 50, 0, 50)
MiniButton.Position = UDim2.new(0, 10, 0.5, -25) -- Cạnh trái màn hình
MiniButton.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
MiniButton.Text = "FLY"
MiniButton.TextColor3 = Color3.fromRGB(255, 255, 255)
MiniButton.Visible = false -- Mặc định ẩn khi mới chạy
Instance.new("UICorner", MiniButton).CornerRadius = UDim.new(0, 10)

-- 3. Nút Đóng trong MainFrame
local CloseBtn = Instance.new("TextButton", MainFrame)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(0.85, 0, 0.05, 0)
CloseBtn.Text = "X"
CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
Instance.new("UICorner", CloseBtn)

-- 4. Chức năng thu nhỏ/mở rộng
CloseBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    MiniButton.Visible = true
end)

MiniButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
    MiniButton.Visible = false
end)

-- 5. Logic Fly (Cơ bản)
local FlyButton = Instance.new("TextButton", MainFrame)
FlyButton.Size = UDim2.new(0.8, 0, 0, 40)
FlyButton.Position = UDim2.new(0.1, 0, 0.3, 0)
FlyButton.Text = "FLY: OFF"
FlyButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)

local SpeedInput = Instance.new("TextBox", MainFrame)
SpeedInput.Size = UDim2.new(0.4, 0, 0, 30)
SpeedInput.Position = UDim2.new(0.4, 0, 0.65, 0)
SpeedInput.PlaceholderText = "Speed"
SpeedInput.Text = "50"

local Flying = false
local LP = game:GetService("Players").LocalPlayer

FlyButton.MouseButton1Click:Connect(function()
    Flying = not Flying
    if Flying then
        FlyButton.Text = "FLY: ON"
        FlyButton.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
        local root = LP.Character:FindFirstChild("HumanoidRootPart")
        local bv = Instance.new("BodyVelocity", root)
        bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        bv.Velocity = Vector3.new(0,0,0)
        
        task.spawn(function()
            while Flying do
                local speed = tonumber(SpeedInput.Text) or 50
                bv.Velocity = game.Workspace.CurrentCamera.CFrame.LookVector * speed
                -- Noclip
                for _, v in pairs(LP.Character:GetDescendants()) do
                    if v:IsA("BasePart") then v.CanCollide = false end
                end
                task.wait()
            end
            bv:Destroy()
        end)
    else
        FlyButton.Text = "FLY: OFF"
        FlyButton.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
    end
end)
