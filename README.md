--[[ Venice | Blox Fruits VFX Killer — ağır lag düşürücü
     Eski cihazlar için. Tüm görsel efekt / doku / ışık katmanını siler. ]]

-- Eski sürüm çalışıyorsa kapat
if getgenv().VeniceVFX and getgenv().VeniceVFX.Active then
    pcall(function() getgenv().VeniceVFX.Stop() end)
end

local CFG = {
    Particles   = true,   -- toz, duman, meyve auraları, hit efektleri
    Trails      = true,   -- kılıç / yumruk izleri
    Beams       = true,   -- lazer, ışın, bağlantı efektleri
    Fire        = true,
    Smoke       = true,
    Sparkles    = true,
    Explosion   = true,   -- patlama görselleri
    Decals      = true,   -- haritadaki sticker/desenler
    Textures    = true,   -- harita yüzey dokuları (en büyük kazanç)
    PBR         = true,   -- SurfaceAppearance
    Highlights  = true,   -- meyve parlamaları, outline'lar
    Lights      = true,   -- PointLight / SpotLight / SurfaceLight
    Sounds      = false,  -- true yaparsan ses de kesilir
    Billboards  = false,  -- oyuncu isim etiketleri
    FlatLighting= true,
    LowQuality  = true,
}

local Players     = game:GetService("Players")
local Lighting    = game:GetService("Lighting")
local WS          = workspace

local Kill = {}
local function add(...) for _, v in ipairs({...}) do Kill[v] = true end end
if CFG.Particles  then add("ParticleEmitter") end
if CFG.Trails     then add("Trail") end
if CFG.Beams      then add("Beam") end
if CFG.Fire       then add("Fire") end
if CFG.Smoke      then add("Smoke") end
if CFG.Sparkles   then add("Sparkles") end
if CFG.Explosion  then add("Explosion") end
if CFG.Decals     then add("Decal") end
if CFG.Textures   then add("Texture") end
if CFG.PBR        then add("SurfaceAppearance") end
if CFG.Highlights then add("Highlight") end
if CFG.Lights     then add("PointLight", "SpotLight", "SurfaceLight") end
if CFG.Sounds     then add("Sound", "SoundGroup") end
if CFG.Billboards then add("BillboardGui") end

local removed, conns = 0, {}

local function strip(inst)
    if Kill[inst.ClassName] and inst.Parent then
        pcall(function() inst:Destroy() end)
        removed += 1
    end
end

local function sweep(root)
    task.spawn(function()
        local list = root:GetDescendants()
        for i = 1, #list do
            strip(list[i])
            if i % 400 == 0 then task.wait() end
        end
    end)
end

local function watch(root)
    conns[#conns + 1] = root.DescendantAdded:Connect(function(d)
        if Kill[d.ClassName] then pcall(function() d:Destroy() end) end
    end)
end

-- 1) Aydınlatmayı düzleştir
if CFG.FlatLighting then
    pcall(function()
        Lighting.GlobalShadows            = false
        Lighting.Brightness               = 2
        Lighting.Ambient                  = Color3.fromRGB(150, 150, 150)
        Lighting.OutdoorAmbient           = Color3.fromRGB(150, 150, 150)
        Lighting.EnvironmentDiffuseScale  = 0
        Lighting.EnvironmentSpecularScale = 0
        Lighting.FogStart, Lighting.FogEnd = 100000, 100000
        Lighting.Technology               = Enum.Technology.Voxel
    end)
    for _, c in ipairs(Lighting:GetChildren()) do
        if c:IsA("PostEffect") or c:IsA("Atmosphere") or c:IsA("Sky") then
            pcall(function() c:Destroy() end)
        end
    end
end

-- 2) Su dalgası / çim detayı
pcall(function()
    WS.Terrain.WaterWaveSize     = 0
    WS.Terrain.WaterWaveSpeed    = 0
    WS.Terrain.WaterReflectance  = 0
    WS.Terrain.WaterTransparency = 0.7
    WS.Terrain.Decoration        = false
end)

-- 3) Render ayarları
if CFG.LowQuality then
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
    pcall(function() settings().Rendering.MeshPartDetail = Enum.RenderLevel.Level01 end)
    pcall(function() settings().Rendering.EagerBulkExecution = true end)
    pcall(function() settings().Rendering.EdxBloomEnabled = false end)
    pcall(function() setfpscap(60) end)
end

-- 4) Mevcut her şeyi tara + yenileri dinle
sweep(WS)
sweep(Lighting)
sweep(game:GetService("ReplicatedStorage"))
watch(WS)
watch(Lighting)
watch(game:GetService("ReplicatedStorage"))

-- 5) Karakter yeniden doğarsa tekrar tara
conns[#conns + 1] = Players.LocalPlayer.CharacterAdded:Connect(function(ch)
    task.wait(0.5)
    sweep(ch)
    watch(ch)
end)

-- API
local API = {Active = true}
function API.Stop()
    API.Active = false
    for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
    conns = {}
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Automatic end)
    print("[Venice] VFX killer kapatıldı. Tam geri dönüş için oyundan çık.")
end
getgenv().VeniceVFX = API

print(("[Venice] VFX killer aktif. Temizlenen öğe: %d"):format(removed))
