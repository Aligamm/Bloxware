-- Blox Fruits: Chest Cycle v9 — multi-tab GUI
-- Farming / Combat / Utility / Server / Info tabs
-- chest cycle + hover-M1 kill NPCs + infinite jump + water walk
-- + anti-AFK + sea TP + server hop + auto hop + welcome screen

local Players          = game:GetService("Players")
local Workspace        = game:GetService("Workspace")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TeleportService  = game:GetService("TeleportService")
local HttpService      = game:GetService("HttpService")

local me = Players.LocalPlayer
if not me then
    repeat task.wait(0.1) until Players.LocalPlayer
    me = Players.LocalPlayer
end

print("[ChestCycle] v9 loaded")
pcall(function() lw.tickrate(120) end)

local CONFIG = {
    rescanInterval    = 3.0,
    npcScanInterval   = 1.5,
    debugInterval     = 5.0,
    windowSize        = Vector2.new(560, 760),
    teleportOffset    = Vector3.new(0, 2.5, 0),
    arriveDist        = 4.5,
    maxFlyTime        = 12.0,
    skipCooldown      = 25.0,
    rubberbandDist    = 80.0,
    jumpDebounce      = 0.12,
    jumpPowerFallback = 50,
    hopCooldown       = 5.0,
    waterPadSize      = Vector3.new(100, 1, 100),
    waterPadY         = -0.5,
    npcFlySpeed       = 160,
    npcArriveDist     = 3.5,
}

local SEA_PLACE_IDS = {
    ["Sea 1"] = 2753915549,
    ["Sea 2"] = 4442272183,
    ["Sea 3"] = 7449423635,
}

local CHEST_ROOTS = { "Chests", "ChestModels", "Map" }
local NPC_ROOTS   = { "Enemies", "Enemys", "NPCS", "NPCs", "Bosses", "Mobs" }

local state = {
    camera        = nil,
    lastChar      = nil,
    lastTick      = os.clock(),
    lastDebug     = 0,
    lastChestScan = -math.huge,
    lastJump      = 0,
    lastHopTry    = -math.huge,
    lastAfk       = os.clock(),
    lastAutoHop   = os.clock(),
    hopBusy       = false,

    chests        = {},
    visited       = {},
    quarantined   = {},
    currentChest  = nil,
    currentKey    = nil,
    flightState   = "idle",
    dwellUntil    = 0,
    flightStarted = 0,
    virtualPos    = nil,

    noclipParts   = {},
    noclipChar    = nil,
    noclipOn      = false,

    waterPad      = nil,
    jumpConn      = nil,
}

local npcKill = {
    phase         = "idle",
    target        = nil,
    virtualPos    = nil,
    lastClick     = 0,
    hoverStarted  = 0,
    lastScanAt    = -math.huge,
    scanned       = {},
    kills         = 0,
    fallbacks     = 0,
}

local reachOriginals = {}
local clickMethod    = nil
local mainWin        = nil

local REACH_PARTS = {
    "Right Arm", "Left Arm", "Right Leg", "Left Leg", "Torso",
    "RightUpperArm", "LeftUpperArm", "RightLowerArm", "LeftLowerArm",
    "RightUpperLeg", "LeftUpperLeg", "RightLowerLeg", "LeftLowerLeg",
    "RightHand", "LeftHand", "RightFoot", "LeftFoot",
    "UpperTorso", "LowerTorso",
}

-- loading screen ---------------------------------------------------------

do
    local ok, w = pcall(function()
        return lw.ui.window("Welcome", { size = CONFIG.windowSize })
    end)
    if ok and w then
        mainWin = w
        task.wait(0.4)
        pcall(function() mainWin.Title = "Chest Cycle v9" end)
        pcall(function() mainWin:SetTitle("Chest Cycle v9") end)
    else
        task.wait(0.4)
    end
end

-- helpers ----------------------------------------------------------------

local function safeGet(obj, key)
    local ok, val = pcall(function() return obj[key] end)
    return ok and val or nil
end

local function readToggle(v)
    if v == nil then return false end
    if type(v) == "boolean" then return v end
    if type(v) == "number" then return v ~= 0 end
    if type(v) == "string" then
        local s = string.lower(v)
        return s ~= "" and s ~= "false" and s ~= "0" and s ~= "off"
    end
    if type(v) == "table" or type(v) == "userdata" then
        for _, k in ipairs({ "value", "Value", "state", "State", "enabled", "Enabled",
                             "active", "Active", "checked", "Checked", "on", "On" }) do
            local f = safeGet(v, k)
            if f ~= nil then return readToggle(f) end
        end
        for _, m in ipairs({ "get", "Get", "read", "Read" }) do
            local fn = safeGet(v, m)
            if type(fn) == "function" then
                local ok, r = pcall(fn)
                if ok and r ~= nil then return readToggle(r) end
            end
        end
    end
    return false
end

local function readNumber(v, fallback)
    if type(v) == "number" then
        if v ~= v or v == math.huge or v == -math.huge then return fallback end
        return v
    end
    if type(v) == "string" then return tonumber(v) or fallback end
    if type(v) == "table" or type(v) == "userdata" then
        for _, k in ipairs({ "value", "Value", "val", "Val", "current", "Current" }) do
            local f = safeGet(v, k)
            if f ~= nil then return readNumber(f, fallback) end
        end
        for _, m in ipairs({ "get", "Get", "read", "Read" }) do
            local fn = safeGet(v, m)
            if type(fn) == "function" then
                local ok, r = pcall(fn)
                if ok and r ~= nil then return readNumber(r, fallback) end
            end
        end
    end
    return fallback
end

local function getRig()
    local ok, char = pcall(function() return me.Character end)
    if not ok or not char then return nil, nil, nil end
    local okR, root = pcall(function() return char:FindFirstChild("HumanoidRootPart") end)
    local okH, hum  = pcall(function() return char:FindFirstChildOfClass("Humanoid") end)
    if okR and root and root:IsA("BasePart") then
        return char, root, okH and hum or nil
    end
    return char, nil, okH and hum or nil
end

local function setRootCFrame(root, pos, lookAtPos)
    if not root or not root.Parent then return end
    pcall(function()
        if lookAtPos then
            root.CFrame = CFrame.lookAt(pos, lookAtPos)
        else
            root.CFrame = CFrame.new(pos)
        end
        root.AssemblyLinearVelocity = Vector3.zero
        root.AssemblyAngularVelocity = Vector3.zero
    end)
end

-- noclip -----------------------------------------------------------------

local function restoreNoclip(char, hum)
    if not state.noclipOn then return end
    for part, orig in pairs(state.noclipParts) do
        if part and part.Parent then
            pcall(function() part.CanCollide = orig end)
        end
    end
    if hum and hum.Parent then
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
    end
    state.noclipParts = {}
    state.noclipChar  = nil
    state.noclipOn    = false
end

local function applyNoclip(char, hum, physics)
    if not char then return end
    if state.noclipChar ~= char then
        restoreNoclip(state.noclipChar, nil)
        state.noclipChar = char
        local ok, desc = pcall(function() return char:GetDescendants() end)
        if ok and desc then
            for _, obj in ipairs(desc) do
                if obj:IsA("BasePart") and state.noclipParts[obj] == nil then
                    local okC, orig = pcall(function() return obj.CanCollide end)
                    state.noclipParts[obj] = okC and orig or true
                end
            end
        end
    end
    for part in pairs(state.noclipParts) do
        if part.Parent then
            pcall(function() part.CanCollide = false end)
        end
    end
    if physics and hum then
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.Physics) end)
    end
    state.noclipOn = true
end

-- reach (limbs transparent, tool handle visible) -------------------------

local function expandPart(part, size, makeTransparent, transparency)
    if not part or not part:IsA("BasePart") then return end
    if not reachOriginals[part] then
        local okS, s = pcall(function() return part.Size end)
        local okT, t = pcall(function() return part.Transparency end)
        reachOriginals[part] = {
            size = okS and s or Vector3.new(1, 1, 1),
            transparency = okT and t or 0,
        }
    end
    local orig = reachOriginals[part]
    pcall(function()
        part.Size = Vector3.new(
            math.max(orig.size.X, size),
            math.max(orig.size.Y, size),
            math.max(orig.size.Z, size)
        )
    end)
    if makeTransparent then
        pcall(function() part.Transparency = transparency end)
    end
end

local function applyReach(char, size, transparency)
    if not char then return end
    for _, name in ipairs(REACH_PARTS) do
        local ok, part = pcall(function() return char:FindFirstChild(name) end)
        if ok and part then expandPart(part, size, true, transparency) end
    end
    local okT, tool = pcall(function() return char:FindFirstChildOfClass("Tool") end)
    if okT and tool then
        local okH, handle = pcall(function() return tool:FindFirstChild("Handle") end)
        if okH and handle then expandPart(handle, size, false, 0) end
    end
end

local function restoreReach()
    for part, data in pairs(reachOriginals) do
        if part and part.Parent then
            pcall(function() part.Size = data.size end)
            pcall(function() part.Transparency = data.transparency end)
        end
    end
    reachOriginals = {}
end

-- M1 click helper --------------------------------------------------------

local function detectClickMethod()
    if clickMethod then return clickMethod end
    if type(input) ~= "table" and type(input) ~= "userdata" then
        warn("[NPC Kill] input library missing")
        return nil
    end
    local paths = {
        { name = "mouse_down_up", fn = function()
            input.mouse_down(1); task.wait(0.015); input.mouse_up(1)
        end },
        { name = "mouse_click_1", fn = function() input.mouse_click(1) end },
        { name = "mouse_click_str", fn = function() input.mouse_click("left") end },
        { name = "left_click", fn = function() input.left_click() end },
    }
    for _, p in ipairs(paths) do
        if pcall(p.fn) then
            clickMethod = p.name
            print("[NPC Kill] click method:", p.name)
            return clickMethod
        end
    end
    warn("[NPC Kill] all click methods failed")
    return nil
end

local function doM1Click(npcPos)
    if not clickMethod then
        if not detectClickMethod() then return end
    end
    local okCam, cam = pcall(function() return Workspace.CurrentCamera end)
    if okCam and cam then
        local okSp, sp = pcall(function() return cam:WorldToScreenPoint(npcPos) end)
        if okSp and sp and input and input.mouse_move_absolute then
            pcall(function()
                input.mouse_move_absolute(Vector2.new(sp.X, sp.Y))
            end)
        end
    end
    if clickMethod == "mouse_down_up" then
        pcall(function() input.mouse_down(1) end)
        task.spawn(function()
            task.wait(0.015)
            pcall(function() input.mouse_up(1) end)
        end)
    elseif clickMethod == "mouse_click_1" then
        pcall(function() input.mouse_click(1) end)
    elseif clickMethod == "mouse_click_str" then
        pcall(function() input.mouse_click("left") end)
    elseif clickMethod == "left_click" then
        pcall(function() input.left_click() end)
    end
end

-- clipboard + link opener (for Info tab) ---------------------------------

local function copyToClipboard(text, label)
    local copied = false
    if type(setclipboard) == "function" and pcall(setclipboard, text) then
        copied = true
    elseif type(lw) == "table" and type(lw.setclipboard) == "function" and pcall(lw.setclipboard, text) then
        copied = true
    elseif type(lw) == "table" and type(lw.copy) == "function" and pcall(lw.copy, text) then
        copied = true
    elseif type(Clipboard) == "table" and type(Clipboard.set) == "function" and pcall(Clipboard.set, text) then
        copied = true
    end
    if copied then
        print("[Info] copied " .. label .. ": " .. text)
    else
        warn("[Info] clipboard unavailable — could not copy " .. label)
    end
    return copied
end

local function openLink(url)
    if type(lw) == "table" then
        for _, name in ipairs({ "open_url", "openUrl", "open_link", "openLink", "open", "browser" }) do
            if type(lw[name]) == "function" then
                if pcall(lw[name], url) then
                    print("[Info] opened link via lw." .. name .. ": " .. url)
                    return true
                end
            end
        end
    end
    local quoted = "'" .. url:gsub("'", "'\\''") .. "'"
    local cmd = "xdg-open " .. quoted .. " >/dev/null 2>&1 || open " .. quoted .. " >/dev/null 2>&1 || cmd /c start \"\" " .. quoted
    if type(os) == "table" and type(os.execute) == "function" then
        if pcall(os.execute, cmd) then
            print("[Info] opened link via os.execute: " .. url)
            return true
        end
    end
    if type(io) == "table" and type(io.popen) == "function" then
        if pcall(io.popen, cmd) then
            print("[Info] opened link via io.popen: " .. url)
            return true
        end
    end
    warn("[Info] could not open link: " .. url)
    return false
end

-- ui registry ------------------------------------------------------------

local ui = {
    uiOk             = false,
    enabled          = nil,
    dwellSlider      = nil,
    rangeSlider      = nil,
    expirySlider     = nil,
    speedSlider      = nil,
    chestWoodenOn    = nil,
    chestSilverOn    = nil,
    chestGoldOn      = nil,
    chestDiamondOn   = nil,
    killNPCsOn       = nil,
    npcRangeSlider   = nil,
    hoverSlider      = nil,
    fallbackToggle   = nil,
    maxHoverSlider   = nil,
    reachSlider      = nil,
    cpsSlider        = nil,
    reachTransSlider = nil,
    infJumpOn        = nil,
    waterWalkOn      = nil,
    manualNoclipOn   = nil,
    antiAfkOn        = nil,
    antiAfkSlider    = nil,
    autoHopOn        = nil,
    autoHopSlider    = nil,
}

local function isInfJumpEnabled()   return ui.uiOk and readToggle(ui.infJumpOn) or false end
local function isWaterWalkEnabled() return ui.uiOk and readToggle(ui.waterWalkOn) or false end
local function isAntiAfkEnabled()   return ui.uiOk and readToggle(ui.antiAfkOn) or false end
local function isKillNPCsEnabled()  return ui.uiOk and readToggle(ui.killNPCsOn) or false end

-- infinite jump ----------------------------------------------------------

local function performInfiniteJump()
    if not isInfJumpEnabled() then return end
    local now = os.clock()
    if (now - state.lastJump) < CONFIG.jumpDebounce then return end
    local _, root, hum = getRig()
    if not root or not hum then return end
    local okS, humState = pcall(function() return hum:GetState() end)
    if okS and (humState == Enum.HumanoidStateType.Dead
                or humState == Enum.HumanoidStateType.Physics) then
        return
    end
    state.lastJump = now
    pcall(function()
        local vel = root.AssemblyLinearVelocity
        local jumpVel = hum.UseJumpPower and hum.JumpPower or hum.JumpHeight
        if type(jumpVel) ~= "number" or jumpVel <= 0 then
            jumpVel = CONFIG.jumpPowerFallback
        elseif not hum.UseJumpPower then
            jumpVel = math.sqrt(2 * Workspace.Gravity * jumpVel)
        end
        root.AssemblyLinearVelocity = Vector3.new(vel.X, math.max(vel.Y, jumpVel), vel.Z)
        hum:ChangeState(Enum.HumanoidStateType.Jumping)
    end)
end

-- water walk -------------------------------------------------------------

local function destroyWaterPad()
    if state.waterPad then
        pcall(function() state.waterPad:Destroy() end)
        state.waterPad = nil
    end
end

local function createWaterPad()
    local ok, pad = pcall(function()
        local p = Instance.new("Part")
        p.Name = "ChestCycle_WaterPad"
        p.Size = CONFIG.waterPadSize
        p.Anchored = true
        p.CanCollide = true
        p.CanQuery = false
        p.CanTouch = false
        p.Transparency = 1
        p.Material = Enum.Material.SmoothPlastic
        p.Parent = Workspace
        return p
    end)
    if ok and pad then
        state.waterPad = pad
        return pad
    end
    return nil
end

local function stepWaterWalk(enabled, root)
    if not enabled or not root then
        destroyWaterPad()
        return
    end
    if state.noclipOn then
        if state.waterPad then
            pcall(function() state.waterPad.CanCollide = false end)
        end
        return
    end
    local pad = state.waterPad
    if not pad or not pad.Parent then
        pad = createWaterPad()
        if not pad then return end
    end
    local okP, pos = pcall(function() return root.Position end)
    if not okP or not pos then return end
    pcall(function()
        pad.CanCollide = true
        pad.CFrame = CFrame.new(pos.X, CONFIG.waterPadY, pos.Z)
    end)
end

-- sea tp / server hop ----------------------------------------------------

local function teleportToSea(seaName)
    local placeId = SEA_PLACE_IDS[seaName]
    if not placeId then
        warn("[SeaTP] Unknown sea:", tostring(seaName))
        return
    end
    if game.PlaceId == placeId then
        print("[SeaTP] Already in " .. seaName)
        return
    end
    print("[SeaTP] Teleporting to " .. seaName .. " (" .. tostring(placeId) .. ")...")
    local ok, err = pcall(function()
        TeleportService:Teleport(placeId, me)
    end)
    if not ok then
        warn("[SeaTP] Teleport failed:", tostring(err))
    end
end

local function fetchHopServers(placeId, cursor)
    local url = string.format(
        "https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100%s",
        placeId,
        cursor and ("&cursor=" .. HttpService:UrlEncode(cursor)) or ""
    )
    local reqFn = (syn and syn.request) or (http and http.request) or http_request or request
    local rawBody
    if type(reqFn) == "function" then
        local ok, res = pcall(reqFn, { Url = url, Method = "GET" })
        if ok and res and res.Body then rawBody = res.Body end
    else
        local ok, body = pcall(function() return game:HttpGet(url) end)
        if ok then rawBody = body end
    end
    if not rawBody then return nil end
    local okDecode, decoded = pcall(function() return HttpService:JSONDecode(rawBody) end)
    if not okDecode or type(decoded) ~= "table" then return nil end
    return decoded
end

local function serverHop()
    local now = os.clock()
    if state.hopBusy or (now - state.lastHopTry) < CONFIG.hopCooldown then
        print("[ServerHop] Cooldown / busy")
        return
    end
    state.hopBusy = true
    state.lastHopTry = now

    task.spawn(function()
        local placeId = game.PlaceId
        local jobId = game.JobId
        local candidates = {}
        local cursor = nil

        for _ = 1, 3 do
            local page = fetchHopServers(placeId, cursor)
            if not page or type(page.data) ~= "table" then break end
            for _, srv in ipairs(page.data) do
                local id = srv.id
                local playing = tonumber(srv.playing) or 0
                local maxPlayers = tonumber(srv.maxPlayers) or 0
                if id and id ~= jobId and playing > 0 and playing < maxPlayers then
                    candidates[#candidates + 1] = id
                end
            end
            cursor = page.nextPageCursor
            if not cursor or #candidates >= 15 then break end
        end

        if #candidates > 0 then
            local targetId = candidates[math.random(1, #candidates)]
            print("[ServerHop] Joining server " .. tostring(targetId))
            local ok, err = pcall(function()
                TeleportService:TeleportToPlaceInstance(placeId, targetId, me)
            end)
            if not ok then
                warn("[ServerHop] Teleport failed:", tostring(err))
            end
        else
            warn("[ServerHop] No alternative servers found; falling back to place teleport")
            pcall(function() TeleportService:Teleport(placeId, me) end)
        end

        task.wait(CONFIG.hopCooldown)
        state.hopBusy = false
    end)
end

-- chest cycle ------------------------------------------------------------

local function chestKey(chest)
    local ok, pos, name = pcall(function() return chest.Position, chest.Name end)
    if not ok or not pos then return nil end
    return string.format("%s@%.0f,%.0f,%.0f", name or "?", pos.X, pos.Y, pos.Z)
end

local function matchesChestFilter(name)
    if not ui.uiOk then return true end
    local wantW = readToggle(ui.chestWoodenOn)
    local wantS = readToggle(ui.chestSilverOn)
    local wantG = readToggle(ui.chestGoldOn)
    local wantD = readToggle(ui.chestDiamondOn)

    if not (wantW or wantS or wantG or wantD) then return true end

    local lname = string.lower(name)
    local isDiamond = lname:find("diamond") ~= nil
    local isGold    = lname:find("gold") ~= nil
    local isSilver  = lname:find("silver") ~= nil
    local isWooden  = not isDiamond and not isGold and not isSilver

    if wantD and isDiamond then return true end
    if wantG and isGold then return true end
    if wantS and isSilver then return true end
    if wantW and isWooden then return true end
    return false
end

local function isChest(obj)
    if not obj or not obj:IsA("BasePart") then return false end
    if not string.lower(obj.Name):match("chest") then return false end
    if not matchesChestFilter(obj.Name) then return false end
    return obj:FindFirstChildWhichIsA("TouchTransmitter", true) ~= nil
        or obj:FindFirstChild("TouchInterest") ~= nil
        or obj:FindFirstChildOfClass("ProximityPrompt") ~= nil
        or obj:FindFirstChildOfClass("ClickDetector") ~= nil
end

local function collectRoots(names, predicate, out, seen)
    local roots = {}
    for _, name in ipairs(names) do
        local sub = Workspace:FindFirstChild(name)
        if sub then roots[#roots + 1] = sub end
    end
    if #roots == 0 then roots[1] = Workspace end
    for _, rootObj in ipairs(roots) do
        local ok, desc = pcall(function() return rootObj:GetDescendants() end)
        if ok and desc then
            for _, obj in ipairs(desc) do
                if predicate(obj) then
                    if seen then
                        local k = chestKey(obj)
                        if k and not seen[k] then
                            seen[k] = true
                            out[#out + 1] = obj
                        end
                    else
                        out[#out + 1] = obj
                    end
                end
            end
        end
    end
end

local function scanChests()
    local found, seen = {}, {}
    collectRoots(CHEST_ROOTS, isChest, found, seen)
    state.chests = found
    state.lastChestScan = os.clock()
    local now = os.clock()
    local visitedToRemove = {}
    for k, t in pairs(state.visited) do
        if not seen[k] and (now - t) > 15 then
            visitedToRemove[#visitedToRemove + 1] = k
        end
    end
    for _, k in ipairs(visitedToRemove) do state.visited[k] = nil end
    local quarantineToRemove = {}
    for k, t in pairs(state.quarantined) do
        if (now - t) >= CONFIG.skipCooldown then
            quarantineToRemove[#quarantineToRemove + 1] = k
        end
    end
    for _, k in ipairs(quarantineToRemove) do state.quarantined[k] = nil end
end

local function isChestValid(chest)
    if not chest or not chest.Parent then return false end
    return (pcall(function() return chest.Position end))
end

local function resetChestFlight()
    state.currentChest  = nil
    state.currentKey    = nil
    state.flightState   = "idle"
    state.dwellUntil    = 0
    state.flightStarted = 0
    state.virtualPos    = nil
end

local function finishChest(quarantine)
    if state.currentKey then
        local now = os.clock()
        if quarantine then
            state.quarantined[state.currentKey] = now
        else
            state.visited[state.currentKey] = now
        end
    end
    resetChestFlight()
end

local function pickNearestChest(pos, maxRange, expiry)
    local best, bestDist, bestKey = nil, math.huge, nil
    local now = os.clock()
    for _, c in ipairs(state.chests) do
        if isChestValid(c) then
            local k = chestKey(c)
            if k then
                local v = state.visited[k]
                local q = state.quarantined[k]
                local ready = (not v or (now - v) >= expiry)
                          and (not q or (now - q) >= CONFIG.skipCooldown)
                if ready then
                    local okP, cpos = pcall(function() return c.Position end)
                    if okP and cpos then
                        local d = (pos - cpos).Magnitude
                        if d < bestDist and d <= maxRange then
                            best, bestDist, bestKey = c, d, k
                        end
                    end
                end
            end
        end
    end
    return best, bestDist, bestKey
end

local function stepChestFlight(now, dt, root, range, expiry, dwellSec, flySpeed)
    local fstate = state.flightState
    if fstate == "idle" then
        if (now - state.lastChestScan) >= CONFIG.rescanInterval or #state.chests == 0 then
            scanChests()
        end
        local okP, rpos = pcall(function() return root.Position end)
        if not okP or not rpos then return end
        local chest, _, key = pickNearestChest(rpos, range, expiry)
        if chest and key then
            state.currentChest  = chest
            state.currentKey    = key
            state.flightState   = "flying"
            state.flightStarted = now
            state.virtualPos    = rpos
        end
        return
    end

    local chest = state.currentChest
    if not isChestValid(chest) then finishChest(false) return end
    local okC, cpos = pcall(function() return chest.Position end)
    if not okC or not cpos then finishChest(false) return end
    local target = cpos + CONFIG.teleportOffset

    if fstate == "flying" then
        if (now - state.flightStarted) >= CONFIG.maxFlyTime then
            finishChest(true) return
        end
        local okP, rpos = pcall(function() return root.Position end)
        if okP and rpos and (not state.virtualPos
                             or (rpos - state.virtualPos).Magnitude > CONFIG.rubberbandDist) then
            state.virtualPos = rpos
        end
        if not state.virtualPos then state.virtualPos = target end
        local delta = target - state.virtualPos
        local dist = delta.Magnitude
        if dist <= CONFIG.arriveDist then
            state.virtualPos  = target
            state.flightState = "dwelling"
            state.dwellUntil  = now + dwellSec
        elseif dist > 1e-4 then
            state.virtualPos += delta.Unit * math.min(flySpeed * dt, dist)
        end
        setRootCFrame(root, state.virtualPos)

    elseif fstate == "dwelling" then
        if now >= state.dwellUntil then finishChest(true) return end
        local bob = math.sin(now * 24) * 0.25
        state.virtualPos = target + Vector3.new(0, bob, 0)
        setRootCFrame(root, state.virtualPos)
    end
end

-- NPC kill ---------------------------------------------------------------

local function checkNPCValid(npc)
    if not npc or not npc.Parent then return false, nil end
    local okH, hum = pcall(function() return npc:FindFirstChildOfClass("Humanoid") end)
    if not (okH and hum) then return false, nil end
    local okHealth, health = pcall(function() return hum.Health end)
    if not (okHealth and health and health > 0) then return false, nil end
    local okR, hrp = pcall(function() return npc:FindFirstChild("HumanoidRootPart") end)
    if not (okR and hrp) then return false, nil end
    local okPos, pos = pcall(function() return hrp.Position end)
    if not (okPos and pos) then return false, nil end
    return true, { hum = hum, hrp = hrp, pos = pos }
end

local function hasLvlMarker(obj, hum)
    local parts = {}
    local okN, n = pcall(function() return obj.Name end)
    if okN and n then parts[#parts + 1] = n end
    local okD, d = pcall(function() return hum.DisplayName end)
    if okD and d then parts[#parts + 1] = d end
    local okD2, d2 = pcall(function() return obj:GetAttribute("DisplayName") end)
    if okD2 and d2 then parts[#parts + 1] = tostring(d2) end

    local combined = string.lower(table.concat(parts, " "))
    if combined:find("lvl") or combined:find("lv.") or combined:find("level") then
        return true
    end
    local okG, guis = pcall(function() return obj:GetDescendants() end)
    if okG and guis then
        for _, g in ipairs(guis) do
            if g:IsA("TextLabel") or g:IsA("TextButton") then
                local okT, txt = pcall(function() return g.Text end)
                if okT and type(txt) == "string" then
                    local lt = string.lower(txt)
                    if lt:find("lvl") or lt:find("lv.") or lt:find("level") then
                        return true
                    end
                end
            end
        end
    end
    for _, attr in ipairs({ "Level", "Lvl", "level", "lvl", "NPCLevel" }) do
        local okA, val = pcall(function() return obj:GetAttribute(attr) end)
        if okA and val ~= nil then return true end
    end
    return false
end

local function isKillableNPC(obj)
    if not obj or not obj.Parent then return false end
    if not obj:IsA("Model") then return false end
    if Players:GetPlayerFromCharacter(obj) then return false end
    local okH, hum = pcall(function() return obj:FindFirstChildOfClass("Humanoid") end)
    if not (okH and hum) then return false end
    local okHealth, health = pcall(function() return hum.Health end)
    if not (okHealth and health and health > 0) then return false end
    local okR, hrp = pcall(function() return obj:FindFirstChild("HumanoidRootPart") end)
    if not (okR and hrp) then return false end
    return hasLvlMarker(obj, hum)
end

local function scanNPCs()
    local found, seen = {}, {}
    local function tryAdd(obj)
        if not obj or seen[obj] then return end
        if not obj:IsA("Model") then return end
        if isKillableNPC(obj) then
            seen[obj] = true
            found[#found + 1] = obj
        end
    end
    for _, name in ipairs(NPC_ROOTS) do
        local folder = Workspace:FindFirstChild(name)
        if folder then
            local ok, desc = pcall(function() return folder:GetDescendants() end)
            if ok and desc then
                for _, obj in ipairs(desc) do tryAdd(obj) end
            end
        end
    end
    local ok, children = pcall(function() return Workspace:GetChildren() end)
    if ok and children then
        for _, obj in ipairs(children) do
            tryAdd(obj)
            if obj:IsA("Model") and not seen[obj] then
                local ok2, sub = pcall(function() return obj:GetChildren() end)
                if ok2 and sub then
                    for _, s in ipairs(sub) do tryAdd(s) end
                end
            end
        end
    end
    return found
end

local function resetNpcKill()
    npcKill.phase        = "idle"
    npcKill.target       = nil
    npcKill.virtualPos   = nil
    npcKill.hoverStarted = 0
    npcKill.lastClick    = 0
end

local function stepNpcKill(now, dt, char, root, range, hoverHeight, cps, maxHover, useFallback)
    if not char or not root then return end
    if (now - npcKill.lastScanAt) >= CONFIG.npcScanInterval then
        npcKill.scanned = scanNPCs()
        npcKill.lastScanAt = now
    end

    if npcKill.phase == "idle" then
        local okR, rpos = pcall(function() return root.Position end)
        if not okR or not rpos then return end
        local best, bestDist = nil, math.huge
        for _, npc in ipairs(npcKill.scanned) do
            local ok, info = checkNPCValid(npc)
            if ok and info then
                local d = (rpos - info.pos).Magnitude
                if d <= range and d < bestDist then
                    best, bestDist = npc, d
                end
            end
        end
        if best then
            npcKill.target     = best
            npcKill.phase      = "tweening"
            npcKill.virtualPos = rpos
        end

    elseif npcKill.phase == "tweening" then
        local target = npcKill.target
        local ok, info = checkNPCValid(target)
        if not ok or not info then resetNpcKill() return end
        local hoverPos = info.pos + Vector3.new(0, hoverHeight, 0)
        if not npcKill.virtualPos then npcKill.virtualPos = hoverPos end
        local delta = hoverPos - npcKill.virtualPos
        local dist  = delta.Magnitude
        if dist <= CONFIG.npcArriveDist then
            npcKill.virtualPos   = hoverPos
            npcKill.phase        = "hovering"
            npcKill.hoverStarted = now
        elseif dist > 1e-4 then
            npcKill.virtualPos = npcKill.virtualPos
                + delta.Unit * math.min(CONFIG.npcFlySpeed * dt, dist)
        end
        setRootCFrame(root, npcKill.virtualPos, info.pos)

    elseif npcKill.phase == "hovering" then
        local target = npcKill.target
        local ok, info = checkNPCValid(target)
        if not ok or not info then
            npcKill.kills = npcKill.kills + 1
            resetNpcKill()
            return
        end
        local hoverPos = info.pos + Vector3.new(0, hoverHeight, 0)
        local bob = math.sin(now * 16) * 0.2
        npcKill.virtualPos = hoverPos + Vector3.new(0, bob, 0)
        setRootCFrame(root, npcKill.virtualPos, info.pos)
        local interval = 1 / math.max(cps, 1)
        if (now - npcKill.lastClick) >= interval then
            doM1Click(info.pos)
            npcKill.lastClick = now
        end
        if useFallback and (now - npcKill.hoverStarted) >= maxHover then
            npcKill.fallbacks = npcKill.fallbacks + 1
            pcall(function() info.hum:TakeDamage(info.hum.Health) end)
            local okH2, h2 = pcall(function() return info.hum.Health end)
            if okH2 and h2 and h2 > 0 then
                pcall(function() info.hum.Health = 0 end)
            end
            resetNpcKill()
        end
    end
end

-- ui setup (multi-tab) ---------------------------------------------------

local function addButton(section, label, callback)
    if not section then return end
    local okB, bfn = pcall(function() return section.button end)
    if okB and type(bfn) == "function" then
        local ok, res = pcall(function() return section:button(label, callback) end)
        if ok then return res end
    end
    local okA, afn = pcall(function() return section.addButton end)
    if okA and type(afn) == "function" then
        local ok, res = pcall(function() return section:addButton(label, callback) end)
        if ok then return res end
    end
    return nil
end

if mainWin then
    ui.uiOk = pcall(function()
        local win = mainWin

        -- TAB 1: Farming
        do
            local tab = win:tab("Farming")
            local left = tab:section("Chest Cycle", "left")
            ui.enabled        = left:toggle("Enable Chest Cycle", false)
            ui.dwellSlider    = left:slider("Dwell (ms)", 200, 2000, 800, { suffix = "ms" })
            ui.rangeSlider    = left:slider("Chest Range", 50, 5000, 1000, { suffix = " studs" })
            ui.expirySlider   = left:slider("Revisit (s)", 30, 300, 90, { suffix = "s" })
            ui.speedSlider    = left:slider("Fly Speed", 50, 500, 180, { suffix = " studs/s" })

            local right = tab:section("Chest Filters", "right")
            ui.chestWoodenOn  = right:toggle("Wooden / Normal", false)
            ui.chestSilverOn  = right:toggle("Silver", false)
            ui.chestGoldOn    = right:toggle("Gold", false)
            ui.chestDiamondOn = right:toggle("Diamond", false)
            addButton(right, "Reset Visited", function()
                state.visited = {}
                state.quarantined = {}
                print("[ChestCycle] visited cleared")
            end)
        end

        -- TAB 2: Combat
        do
            local tab = win:tab("Combat")
            local left = tab:section("NPC Killer", "left")
            ui.killNPCsOn     = left:toggle("Kill Nearby NPCs", false)
            ui.npcRangeSlider = left:slider("NPC Range", 10, 500, 200, { suffix = " studs" })
            ui.hoverSlider    = left:slider("Hover Height", 4, 30, 10, { suffix = " studs" })
            ui.fallbackToggle = left:toggle("Fallback TakeDamage", true)
            ui.maxHoverSlider = left:slider("Max Hover (ms)", 1000, 10000, 3500, { suffix = "ms" })

            local right = tab:section("M1 Attack", "right")
            ui.reachSlider      = right:slider("M1 Reach", 2, 40, 12, { suffix = " studs" })
            ui.cpsSlider        = right:slider("M1 CPS", 5, 30, 15, { suffix = "/s" })
            ui.reachTransSlider = right:slider("Reach Transparency", 0, 1, 0.9, {})
            addButton(right, "Reset Target", function()
                resetNpcKill()
                print("[ChestCycle] NPC target reset")
            end)
        end

        -- TAB 3: Utility
        do
            local tab = win:tab("Utility")
            local left = tab:section("Movement", "left")
            ui.infJumpOn      = left:toggle("Infinite Jump", false)
            ui.waterWalkOn    = left:toggle("Water Walk", false)
            ui.manualNoclipOn = left:toggle("Manual NoClip", false)

            local right = tab:section("Misc", "right")
            ui.antiAfkOn     = right:toggle("Anti-AFK", true)
            ui.antiAfkSlider = right:slider("AFK Interval", 20, 180, 60, { suffix = "s" })
            addButton(right, "Reset Character", function()
                local char, root, hum = getRig()
                if hum then pcall(function() hum.Health = 0 end) end
                print("[ChestCycle] character reset")
            end)
        end

        -- TAB 4: Server
        do
            local tab = win:tab("Server")
            local left = tab:section("Sea Teleport", "left")
            addButton(left, "TP to Sea 1", function() teleportToSea("Sea 1") end)
            addButton(left, "TP to Sea 2", function() teleportToSea("Sea 2") end)
            addButton(left, "TP to Sea 3", function() teleportToSea("Sea 3") end)

            local right = tab:section("Server Actions", "right")
            addButton(right, "Server Hop", serverHop)
            ui.autoHopOn     = right:toggle("Auto Server Hop", false)
            ui.autoHopSlider = right:slider("Auto Hop (min)", 5, 120, 30, { suffix = " min" })
        end

        -- TAB 5: Info
        do
            local tab = win:tab("Info")

            local left = tab:section("Contact", "left")
            addButton(left, "Discord: sudo.pac (copy)", function()
                copyToClipboard("sudo.pac", "Discord")
            end)
            addButton(left, "GitHub: Aligamm (copy + open)", function()
                local url = "https://github.com/Aligamm"
                copyToClipboard(url, "GitHub")
                openLink(url)
            end)
            addButton(left, "Site: b95e.xyz (copy + open)", function()
                local url = "https://b95e.xyz"
                copyToClipboard(url, "Site")
                openLink(url)
            end)

            local right = tab:section("About", "right")
            addButton(right, "Chest Cycle v9", function()
                print("[Info] Chest Cycle v9 — chest cycle, hover-M1 NPC killer, infinite jump, water walk, anti-AFK, sea TP, server hop")
            end)
            addButton(right, "Copy Discord Tag", function()
                copyToClipboard("sudo.pac", "Discord")
            end)
        end
    end)
end

if not ui.uiOk then
    warn("[ChestCycle] lw.ui unavailable; defaults active")
end
print("[ChestCycle] UI setup done, uiOk = " .. tostring(ui.uiOk))

-- top-level event hooks -------------------------------------------------

do
    local ok, conn = pcall(function()
        return UserInputService.JumpRequest:Connect(performInfiniteJump)
    end)
    if ok then
        state.jumpConn = conn
    else
        warn("[ChestCycle] JumpRequest unavailable:", tostring(conn))
    end
end

-- main loop --------------------------------------------------------------

local function runTick()
    local now = os.clock()
    local dt = math.clamp(now - state.lastTick, 0.001, 0.25)
    state.lastTick = now

    local cycleOn  = ui.uiOk and readToggle(ui.enabled) or false
    local dwellSec = ui.uiOk and (readNumber(ui.dwellSlider, 800) / 1000) or 0.8
    local range    = ui.uiOk and readNumber(ui.rangeSlider, 1000) or 1000
    local expiry   = ui.uiOk and readNumber(ui.expirySlider, 90) or 90
    local flySpeed = ui.uiOk and readNumber(ui.speedSlider, 180) or 180

    local killOn    = isKillNPCsEnabled()
    local npcRange  = ui.uiOk and readNumber(ui.npcRangeSlider, 200) or 200
    local hoverH    = ui.uiOk and readNumber(ui.hoverSlider, 10) or 10
    local reachSz   = ui.uiOk and readNumber(ui.reachSlider, 12) or 12
    local cps       = ui.uiOk and readNumber(ui.cpsSlider, 15) or 15
    local maxHover  = ui.uiOk and (readNumber(ui.maxHoverSlider, 3500) / 1000) or 3.5
    local useFb     = ui.uiOk and readToggle(ui.fallbackToggle) or true
    local reachTr   = ui.uiOk and readNumber(ui.reachTransSlider, 0.9) or 0.9

    local manualNc  = ui.uiOk and readToggle(ui.manualNoclipOn) or false
    local waterOn   = isWaterWalkEnabled()
    local afkOn     = ui.uiOk and isAntiAfkEnabled() or false
    local afkInt    = ui.uiOk and readNumber(ui.antiAfkSlider, 60) or 60

    local autoHopOn  = ui.uiOk and readToggle(ui.autoHopOn) or false
    local autoHopMin = ui.uiOk and readNumber(ui.autoHopSlider, 30) or 30

    local char, root, hum = getRig()

    if char ~= state.lastChar then
        restoreNoclip(state.lastChar, nil)
        restoreReach()
        state.lastChar = char
        resetChestFlight()
        resetNpcKill()
        destroyWaterPad()
    end

    if killOn and char then
        applyReach(char, reachSz, reachTr)
    elseif next(reachOriginals) ~= nil then
        restoreReach()
    end

    local flying = (killOn or cycleOn) and char and root
    if flying then
        applyNoclip(char, hum, true)
    elseif manualNc and char then
        applyNoclip(char, hum, false)
    else
        restoreNoclip(char, hum)
    end

    if killOn and char and root then
        stepNpcKill(now, dt, char, root, npcRange, hoverH, cps, maxHover, useFb)
        pcall(function() root.AssemblyLinearVelocity = Vector3.zero end)
        if state.flightState ~= "idle" then resetChestFlight() end
    elseif cycleOn and char and root then
        stepChestFlight(now, dt, root, range, expiry, dwellSec, flySpeed)
        pcall(function() root.AssemblyLinearVelocity = Vector3.zero end)
        if npcKill.phase ~= "idle" then resetNpcKill() end
    else
        if state.flightState ~= "idle" then resetChestFlight() end
        if npcKill.phase ~= "idle" then resetNpcKill() end
    end

    stepWaterWalk(waterOn, root)

    if afkOn and (now - state.lastAfk) >= afkInt then
        state.lastAfk = now
        pcall(function()
            if input and input.mouse_move_absolute then
                input.mouse_move_absolute(Vector2.new(100, 100))
                task.wait(0.05)
                input.mouse_move_absolute(Vector2.new(101, 100))
            end
        end)
    end

    if autoHopOn and (now - state.lastAutoHop) >= (autoHopMin * 60) then
        state.lastAutoHop = now
        print("[AutoHop] interval reached, hopping")
        serverHop()
    end

    if (now - state.lastDebug) >= CONFIG.debugInterval then
        state.lastDebug = now
        print(string.format(
            "[v9] cycle=%s kill=%s phase=%s npcs=%d kills=%d fb=%d state=%s chests=%d nc=%s pad=%s",
            tostring(cycleOn), tostring(killOn), npcKill.phase,
            #npcKill.scanned, npcKill.kills, npcKill.fallbacks,
            state.flightState, #state.chests,
            tostring(state.noclipOn), tostring(state.waterPad ~= nil)
        ))
    end
end

local okHeartbeat, heartbeatConn = pcall(function()
    return RunService.Heartbeat:Connect(function()
        local ok, err = pcall(runTick)
        if not ok then warn("[ChestCycle] tick error:", tostring(err)) end
    end)
end)

if not okHeartbeat then
    warn("[ChestCycle] Heartbeat unavailable:", tostring(heartbeatConn))
    task.spawn(function()
        while true do
            local ok, err = pcall(runTick)
            if not ok then warn("[ChestCycle] tick error:", tostring(err)) end
            task.wait(0.05)
        end
    end)
end

print("[ChestCycle] v9 running")
