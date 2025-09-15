-- Server Sniper Automático – Ultra Seguro e Agressivo
-- Créditos: Sua mãe 🩵

local HttpService = game:GetService("HttpService")
local TeleportService = game:GetService("TeleportService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local placeId = game.PlaceId

-- Configurações
local PING_LIMIT = 9999           -- Máximo ping aceitável (muito alto, só para filtrar)
local WAIT_BETWEEN = 0.5           -- Delay entre cada tentativa
local MAX_SERVERS_PER_PAGE = 100

-- Função para pegar servidores do Roblox
local function getServers(cursor)
local url = "https://games.roblox.com/v1/games/"..placeId.."/servers/Public?limit="..MAX_SERVERS_PER_PAGE
if cursor then
url = url .. "&cursor=" .. cursor
end
local success, response = pcall(function()
return HttpService:JSONDecode(game:HttpGet(url))
end)
if success and response and response.data then
return response.data, response.nextPageCursor
else
warn("Erro ao pegar lista de servidores:", response)
return {}, nil
end
end

-- Função que retorna o servidor “melhor” disponível
local function findBestServer()
local bestServer = nil
local cursor = nil

repeat  
    local servers, nextCursor = getServers(cursor)  
    if #servers > 0 then  
        for _, server in ipairs(servers) do  
            if server.playing < server.maxPlayers and server.id ~= game.JobId then  
                if not bestServer or (server.ping or math.huge) < (bestServer.ping or math.huge) then  
                    bestServer = server  
                end  
            end  
        end  
    end  
    cursor = nextCursor  
until not cursor  
return bestServer

end

-- Loop principal
while true do
local server = findBestServer()
if server then
print(("Teleportando para servidor: %s | Jogadores: %d/%d | Ping: %d"):format(
server.id, server.playing, server.maxPlayers, server.ping or 0))
pcall(function()
TeleportService:TeleportToPlaceInstance(placeId, server.id, player)
end)
break -- teleport reinicia o jogador
else
print("Nenhum servidor bom encontrado. Tentando novamente em "..WAIT_BETWEEN.."s...")
wait(WAIT_BETWEEN)
end
end
