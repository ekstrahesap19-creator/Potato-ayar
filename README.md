--[[
    Blox Fruits — SUPER POTATO MODE (Ultra FPS)
    Client-side visual nuke. Executor gerekir (Delta, vb.).
    Kullanım: Kodu executor'a yapıştır, Execute'e bas.
    Geri almak istersen: oyunu yeniden başlat (Rejoin).
]]

local Players      = game:GetService("Players")
local Lighting     = game:GetService("Lighting")
local Workspace    = game:GetService("Workspace")
local RunService   = game:GetService("RunService")
local StarterGui   = game:GetService("StarterGui")
local LP           = Players.LocalPlayer

-- ============ AYARLAR ============
local CFG = {
    FPS_CAP           = 60,      -- 0 = sınırsız, 60 = sabit
    REMOVE_EFFECTS    = true,    -- particle, trail, beam, smoke, fire
    REMOVE_DECALS     = true,    -- sticker, yazı, resim
    REMOVE_TEXTURES   = true,    -- MeshPart ve BasePart dokuları
    FLATTEN_MATERIALS = true,    -- her şeyi SmoothPlastic yap
    KILL_SHADOWS      = true,    -- gölgeleri kapat
    KILL_POST_FX      = true,    -- bloom, blur, color correction
    KILL_WATER_FX     = true,    -- su dalgaları, yansıma
    DISTANCE_CULL     = true,    -- uzaktaki oyuncuları gizle
    CULL_DISTANCE     = 380,     -- stud cinsinden
    GC_INTERVAL       = 45,      -- saniye
    SCAN_BATCH        = 50,      -- her batch arası task.wait
}
-- =================================

-- ---------- YARDIMCI FONKSİYONLAR ----------
local function safeSet(obj, prop, value)
    pcall(function()
        obj[prop] = value
    end)
end

local function isEffect(obj)
    return obj:IsA("ParticleEmitter")
        or obj:IsA("Trail")
        or obj:IsA("Beam")
        or obj:IsA("Smoke")
        or obj:IsA("Fire")
        or obj:IsA("Sparkles")
        or obj:IsA("Explosion")
end

local function isDecal(obj)
    return obj:IsA("Decal") or obj:IsA("Texture")
end

local function isBasePart(obj)
    return obj:IsA("BasePart") or obj:IsA("MeshPart")
end

local function nukeObject(obj)
    if not obj then return end

    if CFG.REMOVE_EFFECTS and isEffect(obj) then
        if obj:IsA("Explosion") then
            safeSet(obj, "Visible", false)
        else
            obj:Destroy()
        end
        return
    end

    if CFG.REMOVE_DECALS and isDecal(obj) then
        obj:Destroy()
        return
    end

    if isBasePart(obj) then
        if CFG.FLATTEN_MATERIALS then
            safeSet(obj, "Material", Enum.Material.SmoothPlastic)
        end
        if CFG.KILL_SHADOWS then
            safeSet(obj, "CastShadow", false)
        end
        safeSet(obj, "Reflectance", 0)

        if CFG.REMOVE_TEXTURES then
            if obj:IsA("MeshPart") then
                safeSet(obj, "TextureID", "")
            elseif obj:IsA("BasePart") then
                safeSet(obj, "TextureID", "")
            end
        end
    end
end

-- ---------- 1) LIGHTING / POST-FX ----------
local function nukeLighting()
    safeSet(Lighting, "GlobalShadows", false)
    safeSet(Lighting, "ShadowSoftness", 0)
    safeSet(Lighting, "EnvironmentDiffuseScale", 0)
    safeSet(Lighting, "EnvironmentSpecularScale", 0)
    safeSet(Lighting, "FogEnd", 1e9)
    safeSet(Lighting, "Brightness", 1)
    safeSet(Lighting, "Technology", Enum.LightingTechnology.Compatibility)

    if CFG.KILL_POST_FX then
        local postTypes = {
            "BloomEffect", "BlurEffect", "ColorCorrectionEffect",
            "DepthOfFieldEffect", "SunRaysEffect", "SelectionEffect"
        }
        for _, obj in ipairs(Lighting:GetDescendants()) do
            for _, t in ipairs(postTypes) do
                if obj:IsA(t) then
                    safeSet(obj, "Enabled", false)
                    obj:Destroy()
                end
            end
        end
    end

    -- Sky nesnesini kaldır (ekstra yük)
    for _, obj in ipairs(Lighting:GetChildren()) do
        if obj:IsA("Sky") then obj:Destroy() end
    end
end

-- ---------- 2) TERRAIN / SU ----------
local function nukeTerrain()
    local terrain = Workspace:FindFirstChildOfClass("Terrain")
    if not terrain then return end

    if CFG.KILL_WATER_FX then
        safeSet(terrain, "WaterWaveSize", 0)
        safeSet(terrain, "WaterWaveSpeed", 0)
        safeSet(terrain, "WaterReflectance", 0)
        safeSet(terrain, "WaterTransparency", 1)
    end
end

-- ---------- 3) WORKSPACE TARAMASI ----------
local function initialScan()
    local list = Workspace:GetDescendants()
    for i = 1, #list do
        nukeObject(list[i])
        if i % CFG.SCAN_BATCH == 0 then
            task.wait()
        end
    end
end

-- ---------- 4) YENİ GELEN EFEKTLERİ TEMİZLE ----------
local function hookNewObjects()
    Workspace.DescendantAdded:Connect(function(obj)
        task.defer(function()
            nukeObject(obj)
        end)
    end)
end

-- ---------- 5) UZAKTAKİ OYUNCULARI GİZLE ----------
local function startDistanceCulling()
    if not CFG.DISTANCE_CULL then return end

    local function cullPlayers()
        local root = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
        if not root then return end
        local myPos = root.Position

        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LP and plr.Character then
                local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
                if hrp then
                    local dist = (hrp.Position - myPos).Magnitude
                    for _, part in ipairs(plr.Character:GetDescendants()) do
                        if part:IsA("BasePart") then
                            if dist > CFG.CULL_DISTANCE then
                                part.LocalTransparencyModifier = 1
                            else
                                part.LocalTransparencyModifier = 0
                            end
                        end
                    end
                end
            end
        end
    end

    task.spawn(function()
        while task.wait(0.5) do
            pcall(cullPlayers)
        end
    end)
end

-- ---------- 6) ÇÖP TOPLAMA ----------
local function startGC()
    task.spawn(function()
        while task.wait(CFG.GC_INTERVAL) do
            pcall(function()
                collectgarbage("collect")
            end)
        end
    end)
end

-- ---------- 7) FPS CAP ----------
local function applyFPSCap()
    if not CFG.FPS_CAP or CFG.FPS_CAP <= 0 then return end
    pcall(function()
        if setfpscap then
            setfpscap(CFG.FPS_CAP)
        end
    end)
end

-- ---------- 8) RENDER KALİTESİ ----------
local function lowerRenderQuality()
    pcall(function()
        settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
    end)
    pcall(function()
        RunService:Set3DVR(false)
    end)
end

-- ============ ÇALIŞTIR ============
local function main()
    lowerRenderQuality()
    applyFPSCap()
    nukeLighting()
    nukeTerrain()
    initialScan()
    hookNewObjects()
    startDistanceCulling()
    startGC()

    -- Bildirim
    pcall(function()
        StarterGui:SetCore("SendNotification", {
            Title = "abyss",
            Text = "Efektler süpürüldü. FPS serbest ðŸ”¥",
            Duration = 4
        })
    end)
end

main()
