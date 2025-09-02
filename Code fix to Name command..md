**Code fix to "Name" command.**



**--// Services**

local Players = game:GetService("Players")



**--// Config**

local GROUP\_ID = 1234567     **-- your group id here**

local MIN\_RANK = 100         **-- minimum rank number for MR+**



**--// Function: Create floating two-line name tag**

local function namePlayerAboveHead(player, usernameText, titleText)

&nbsp;   local character = player.Character or player.CharacterAdded:Wait()

&nbsp;   local head = character:WaitForChild("Head")



    **-- Clean old tag**

&nbsp;   local existing = head:FindFirstChild("NameBillboard")

&nbsp;   if existing then

&nbsp;       existing:Destroy()

&nbsp;   end



&nbsp;   **-- BillboardGui**

&nbsp;   local billboard = Instance.new("BillboardGui")

&nbsp;   billboard.Name = "NameBillboard"

&nbsp;   billboard.Adornee = head

&nbsp;   billboard.Size = UDim2.new(0, 200, 0, 50)

&nbsp;   billboard.StudsOffset = Vector3.new(0, 2, 0)

&nbsp;   billboard.AlwaysOnTop = true

&nbsp;   billboard.Parent = head



&nbsp;   **-- Top line**

&nbsp;   local usernameLabel = Instance.new("TextLabel")

&nbsp;   usernameLabel.BackgroundTransparency = 1

&nbsp;   usernameLabel.Size = UDim2.new(1, 0, 0.5, 0)

&nbsp;   usernameLabel.Position = UDim2.new(0, 0, 0, 0)

&nbsp;   usernameLabel.Font = Enum.Font.GothamBold

&nbsp;   usernameLabel.TextScaled = true

&nbsp;   usernameLabel.TextColor3 = Color3.new(1, 1, 1)

&nbsp;   usernameLabel.TextStrokeTransparency = 0.5

&nbsp;   usernameLabel.Text = usernameText or player.Name

&nbsp;   usernameLabel.Parent = billboard



&nbsp;   **-- Bottom line**

&nbsp;   local titleLabel = Instance.new("TextLabel")

&nbsp;   titleLabel.BackgroundTransparency = 1

&nbsp;   titleLabel.Size = UDim2.new(1, 0, 0.5, 0)

&nbsp;   titleLabel.Position = UDim2.new(0, 0, 0.5, 0)

&nbsp;   titleLabel.Font = Enum.Font.Gotham

&nbsp;   titleLabel.TextScaled = true

&nbsp;   titleLabel.TextColor3 = Color3.new(1, 1, 1)

&nbsp;   titleLabel.TextStrokeTransparency = 0.5

&nbsp;   titleLabel.Text = titleText or ""

&nbsp;   titleLabel.Parent = billboard

end



**--// Chat command listener**

Players.PlayerChatted:Connect(function(player, message)

&nbsp;   **-- Only check messages that start with "name "**

&nbsp;   if message:lower():sub(1,5) == "name " then

&nbsp;       **-- Check rank**

&nbsp;       local rank = player:GetRankInGroup(GROUP\_ID)

&nbsp;       if rank >= MIN\_RANK then

&nbsp;           **-- Break message into parts: name username something...**

&nbsp;           local args = string.split(message, " ")

&nbsp;           local targetName = args\[2]

&nbsp;           if not targetName then return end



&nbsp;           **-- Recombine rest as the title text**

&nbsp;           table.remove(args, 1) -- remove "name"

&nbsp;           table.remove(args, 1) -- remove username

&nbsp;           local titleText = table.concat(args, " ")



&nbsp;           **-- Find target player**

&nbsp;           local targetPlayer = Players:FindFirstChild(targetName)

&nbsp;           if targetPlayer then

&nbsp;               namePlayerAboveHead(targetPlayer, targetPlayer.Name, titleText)

&nbsp;           else

&nbsp;               **-- You could add a message to the player here, for example:**

                **-- print("Target player not found.")**

&nbsp;           end

&nbsp;       else

&nbsp;           **-- optional: notify if not allowed**

            **-- e.g., print("Player not high enough rank")**

&nbsp;       end

&nbsp;   end

end)

