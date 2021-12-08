# Welcome to the openvr_fsr wiki!

## Tested games

Game|Engine|dll location|Works?|Images to compare §|Extra Notes
---|---|---|---|---|---
Blade Runner 9732|Unity|(gamedir)\BR9732_Data\Plugins|Yes|https://imgsli.com/ODU0MTQ|
DCS World|Custom?|`steamapps/common`/DCSWorld/bin/ |Yes|%TODO%|[issue 14](https://github.com/fholger/openvr_fsr/issues/14)
Dirt 2|%TODO%|%TODO%|Yes*|%TODO%| very dark [issue #10](https://github.com/fholger/openvr_fsr/issues/10)
Elite Dangerous: Odyssey|Cobra|`steamapps\common`\\Elite Dangerous\\Products\\elite-dangerous-odyssey-64\\Openvr\\win64|Yes||
Fallout 4 VR|Creation Engine|%TODO% |Yes|https://imgsli.com/NjAxNTE/0/1|
House of the Dying Sun|Unknown|steamapps\common\DyingSun\dyingsun_Data\Plugins|Partial| |Visuals and function are flawless but stick input appears to stop working when used. Unable to resolve via current troubleshooting.||
IL-2 Sturmovik: Battle of Stalingrad|Digital Warfare|steamapps\common\IL-2 Sturmovik Battle of Stalingrad\bin\game|Yes| |If you experience double-vision when using, add the line `"radius": 2` to openvr_mod.cfg within the FSR settings.||
Kayak VR|Unreal|(gamedir)\Engine\Binaries\ThirdParty\OpenVR|Yes||
Medal of Honor Above and Beyond|Unreal|(gamedir)\Engine\Binaries\ThirdParty\OpenVR\OpenVRv1_5_17\Win64|Yes*||UI elements are affected [issue 32](https://github.com/fholger/openvr_fsr/issues/32)
Myst 2021|Unreal Engine 4|(gamedir)\Engine\Binaries\ThirdParty\OpenVR|Yes||
No Man's Sky|Custom|steamapps\common\No Man's Sky\Binaries|Yes||
Project Wingman|Unreal 4|`steamapps/common`/Project Wingman/Engine/Binaries/ThirdParty/OpenVR/OpenVRv1_5_17/Win64/ |Yes|%TODO%|
Risk of Rain 2 (with VR Mod)|Unity|(gamedir)\\Risk of Rain 2_Data\\Plugins|Yes||The openvr_api.dll won't be in the folder if the game has not been launched in VR at least once. The mod won't work if the Oculus Mode setting is enabled so make sure to use SteamVR.
Skyrim VR|Creation Engine|%TODO% |Yes|https://imgsli.com/NjAxNTM/0/1|
Star Wars: Squadrons|Frostbite 3|steamapps\common\STAR WARS Squadrons|Yes|---|In order to work, Easy Anti Cheat must be disabled with a simple renaming, as is described here: https://www.pcgamingwiki.com/wiki/Star_Wars:_Squadrons - Caveat: Disabling Anti Cheat may cause issues for online multiplayer use.|
Subnautica|Unity|(gamedir)\\Subnautica_Data\\Plugins|Yes||
Swordsman VR|---|ViveApps\\0b1cf65b-8d1d-4d4e-be9d-9f4b74050d1b\\1626724819\\WindowsNoEditor\\Engine\\Binaries\\ThirdParty\\OpenVR\\OpenVRv1_5_17\\Win64|Yes|---|game location is for viveport.
The Lab|Unity|steamapps\\common\\The Lab (3 different folders for the different games, choose which one you want to use it with)|Yes|Without FSR: https://i.imgur.com/Rt21AJt.png With FSR: https://i.imgur.com/41JiwyT.png|Seems to work fully but sometimes performance results can be different if you launch the game multiple times
The Room VR|---|---|Yes|---|
Vox Machinae|Unity|steamapps\\common\\Vox Machinae\\vm_Data\\Plugins\\x86_64|Yes| |If you experience double-vision when using, add the line `"radius": 2` to openvr_mod.cfg within the FSR settings.
X-plane 11|Custom, OpenCl & Vulkan|`steamapps/common`/X-Plane 11/Resources/dlls/64 |No|https://imgsli.com/NjA3MjE/0/3|XP11 Vulkan+VR is unstable so no results; Vulkan is not supported by the mod, so all it does is downscale the render resolution without the actual FSR upscale



[§] (**TLDR: Please do not judge the quality of FSR solely by this mod :)** ) Important Disclaimer: This is a best-community-effort experiment and hack to bring this upscaling technique to VR games that do not support it natively. Please understand that the approach taken here cannot guarantee the optimal quality that FSR might, in theory, be capable of. AMD has specific recommendations on where and how FSR should be placed in the render pipeline. Due to the nature of this generic hack, I (the mod creator) cannot guarantee nor control that all of these recommendations are actually met for any particular game. Please do not judge the quality of FSR solely by this mod :)

Tip for **DCS World** :
There is a small caveat when using this driver/mod, in that it is only used by the game when started in SteamVR.
Users of Oculus headsets will not see any enhancement because the driver/mod is simply not used.
The solution is to start the game with the `--force_steam_VR` option.