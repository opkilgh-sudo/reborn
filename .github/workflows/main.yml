local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Auto Block Reborn",
    LoadingTitle = "Logic & UI Restored",
    LoadingSubtitle = "by Guest 1337",
    ConfigurationSaving = { Enabled = false }
})

local LP = game:GetService("Players").LocalPlayer
local RS = game:GetService("RunService")
local ReSt = game:GetService("ReplicatedStorage")

-- [[ GLOBAL SETTINGS ]]
_G.AutoBlock = true
_G.Dist = 13
_G.Delay = 0.04
_G.FaceCheck = false
_G.WallCheck = false
_G.RegenEnabled = false
_G.CustomRegenValue = 20
local showRing = true

-- [[ 1. DATABASE (56 IDs) ]]
local sDB = {}
local idList = {
    "102228729296384", "140242176732868", "112809109188560", "136323728355613",
    "115026634746636", "84116622032112", "108907358619313", "127793641088496",
    "86174610237192", "95079963655241", "101199185291628", "119942598489800",
    "84307400688050", "113037804008732", "105200830849301", "75330693422988",
    "82221759983649", "109348678063422", "81702359653578", "85853080745515",
    "108610718831698", "112395455254818", "109431876587852", "12222216",
    "79980897195554", "119583605486352", "71834552297085", "116581754553533",
    "86833981571073", "110372418055226", "105840448036441", "86494585504534",
    "80516583309685", "131406927389838", "89004992452376", "117231507259853",
    "101698569375359", "101553872555606", "140412278320643", "106300477136129",
    "117173212095661", "104910828105172", "140194172008986", "85544168523099",
    "114506382930939", "99829427721752", "120059928759346", "104625283622511",
    "105316545074913", "126131675979001", "82336352305186", "93366464803829",
    "84069821282466", "128856426573270", "121954639447247", "128195973631079"
}
for _, id in ipairs(idList) do sDB[id] = true end

-- [[ 2. CORE FUNCTIONS ]]
local function updateStamina()
    local success, sprintMod = pcall(function() 
        return require(ReSt:WaitForChild("Systems"):WaitForChild("Character"):WaitForChild("Game"):WaitForChild("Sprinting")) 
    end)
    if success and sprintMod then 
        sprintMod.RegenRate = _G.RegenEnabled and _G.CustomRegenValue or 20 
    end
end

local function execBlock()
    local remote = ReSt:FindFirstChild("Modules") and ReSt.Modules.Network:FindFirstChild("RemoteEvent")
    if remote then 
        remote:FireServer("UseActorAbility", {buffer.fromstring("\"Block\"")}) 
    end
end

-- [[ 3. UI TABS ]]
local TabSurv = Window:CreateTab("Survivor") 
TabSurv:CreateToggle({Name = "Auto Block", CurrentValue = _G.AutoBlock, Callback = function(v) _G.AutoBlock = v end})
TabSurv:CreateSlider({Name = "Block Dist", Range = {1, 35}, Increment = 1, CurrentValue = 13, Callback = function(v) _G.Dist = v end})
TabSurv:CreateSlider({Name = "Block Delay (ms)", Range = {0, 100}, Increment = 1, CurrentValue = 4, Callback = function(v) _G.Delay = v/100 end})
TabSurv:CreateToggle({Name = "Face Check", CurrentValue = _G.FaceCheck, Callback = function(v) _G.FaceCheck = v end})
TabSurv:CreateToggle({Name = "Wall Check", CurrentValue = _G.WallCheck, Callback = function(v) _G.WallCheck = v end})

local TabMove = Window:CreateTab("Stamina")
TabMove:CreateToggle({Name = "Enable Custom Regen", CurrentValue = _G.RegenEnabled, Callback = function(v) _G.RegenEnabled = v updateStamina() end})
TabMove:CreateInput({
    Name = "Regen Value",
    PlaceholderText = "Default: 20",
    RemoveTextAfterFocusLost = false,
    Callback = function(Text)
        _G.CustomRegenValue = tonumber(Text) or 20
        updateStamina()
    end,
})

local TabVisual = Window:CreateTab("Visuals")
TabVisual:CreateToggle({Name = "Show Range Ring", CurrentValue = true, Callback = function(v) showRing = v end})

-- [[ 4. MAIN LOGIC ]]
workspace.DescendantAdded:Connect(function(child)
    if _G.AutoBlock and child:IsA("Sound") then
        local soundId = tostring(child.SoundId):match("%d+")
        if soundId and sDB[soundId] then
            local parent = child.Parent
            local targetPart = parent:IsA("BasePart") and parent or (parent:IsA("Model") and parent:FindFirstChild("HumanoidRootPart"))
            if targetPart and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then 
                task.spawn(function()
                    local startTime = tick()
                    while tick() - startTime < 0.8 do
                        local charPart = LP.Character.HumanoidRootPart
                        local dist = (charPart.Position - targetPart.Position).Magnitude
                        
                        if dist <= _G.Dist then
                            -- Wall Check
                            if _G.WallCheck then
                                local rayParams = RaycastParams.new()
                                rayParams.FilterType = Enum.RaycastFilterType.Exclude
                                rayParams.FilterDescendantsInstances = {LP.Character, targetPart.Parent}
                                local rayResult = workspace:Raycast(charPart.Position, (targetPart.Position - charPart.Position).Unit * dist, rayParams)
                                if rayResult then return end
                            end
                            -- Face Check
                            if _G.FaceCheck then
                                local dot = charPart.CFrame.LookVector:Dot((targetPart.Position - charPart.Position).Unit)
                                if dot < 0.3 then return end
                            end
                            
                            if _G.Delay > 0 then task.wait(_G.Delay) end
                            execBlock()
                            break
                        end
                        task.wait()
                    end
                end)
            end
        end
    end
end)

-- Vision Ring Render
local ringPart = Instance.new("Part", workspace)
ringPart.Size, ringPart.Shape, ringPart.Anchored, ringPart.CanCollide = Vector3.new(0.2, 2, 2), Enum.PartType.Cylinder, true, false
ringPart.Transparency, ringPart.Material, ringPart.Color = 1, Enum.Material.Neon, Color3.fromRGB(255, 0, 0)

RS.RenderStepped:Connect(function()
    local killer = workspace.Players.Killers:FindFirstChildWhichIsA("Model")
    if showRing and killer and killer:FindFirstChild("HumanoidRootPart") then
        ringPart.CFrame = CFrame.new(killer.HumanoidRootPart.Position - Vector3.new(0, 2.95, 0)) * CFrame.Angles(0, 0, math.rad(90))
        ringPart.Transparency = 0.5
        ringPart.Size = Vector3.new(0.2, _G.Dist*2, _G.Dist*2)
    else
        ringPart.Transparency = 1
    end
end)

updateStamina()
