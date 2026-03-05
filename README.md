local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")

local placeId = game.PlaceId
local jobId = "b0db7f6f-857a-48d0-820f-953053ba324b"

TeleportService:TeleportToPlaceInstance(placeId, jobId, Players.LocalPlayer)
