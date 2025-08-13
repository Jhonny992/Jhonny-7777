-- carregar
local Fluent = loadstring(game:HttpGet("https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"))()

local Window = Fluent:CreateWindow({
    Title = "Farm.." .. Fluent.Version,
    TabWidth = 200, Size = UDim2.fromOffset(400, 300), Theme = "Dark"
})

local Tabs = {
    Main = Window:AddTab({ Title = "MENU" }),
    Settings = Window:AddTab({ Title = "Settings", Icon = "settings" })
}
-- parágrafos
Tabs.Main:AddParagraph({ Title = "YT JUBILEU", Content = "FARM" })

-- botões
Tabs.Main:AddButton({ Title = "Farm", Callback = function() 
while true do
game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("EventEvents"):WaitForChild("KillEvilEye"):InvokeServer()

game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("EventEvents"):WaitForChild("SpawnEvilEye"):InvokeServer()
Wait()
end
end })

