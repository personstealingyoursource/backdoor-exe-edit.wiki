Remotes for game, numbers are sections and the order of the games
A = medium sizez
B = figure it out yourself
C = above

1 = order of the game
e.g a1, c2, b1

A1

`mouse = game.Players.LocalPlayer:GetMouse()`
`function onPress(key)`
   `if  key:lower () == "r" then`
  `game:GetService("ReplicatedStorage").Remotes.ToggleAsset:InvokeServer(169602103)`
      `game.Players.LocalPlayer.Backpack.RocketJumper.Parent = game.Players.LocalPlayer.Character`
      `while wait() do`
`game.Players.LocalPlayer.Character.RocketJumper.FireRocket:FireServer(game.Players.LocalPlayer.Character.Head.Position,mouse.Hit.p)`
`end`
   `end`
`end`

`mouse.KeyDown:connect(onPress)`

-



