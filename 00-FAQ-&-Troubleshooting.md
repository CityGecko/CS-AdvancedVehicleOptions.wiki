# Good to know - Read before asking
## 01 Audit Cities:Skylines with the Mod Compatibility Checker
Before asking any questions in the comment section, it is highly recommended to subscribe to the Mod Compatibility checker and review the created log. It will help you to eliminate incompatibilities between installed mods.

[Mod Compatibility Checker on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2034713132)

## 02 AVO Spawn Button shows "Spawning is managed by Cities:Skylines / IPT / TLM" and cannot be disabled
Obsolete with 1.9.3
~Since Campus DLC the Cities:Skylines Transport Line manager has taken over control over the following vehicles: Blimps, Bus, Trolleybus, Tram, Monorail and Metro. Improved Public Transport as well as Transport Lines Manager use this ingame functionality to control the vehicle queue.~

~No matter what the user selects in Advanced Vehicle Options, the game itself (or the mods) will spawn disabled vehicles. Due to this game behaviour, the Spawn Control for these vehicles was set to "always enabled", as it has no effect anyway on the game anymore.~

~Learn [here ](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/03-Tutorial-Transport-Lines) how to set up Transport Lines in the Cities:Skylines Transport Line manager.~

## 03 AVO value fields showing "IPT" or "TLM"
Obsolete with 1.9.3
~Improved Public Transport (IPT) and Transport Lines Manager (TLM) have own options to specify Maximum Speed and Capacity. If these mods are active, AVO will give the priority for changing these settings to IPT or TLM. If you still want to change the settins in AVO, go to the [Mod Option Panel](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/01-Mod-Panel-Options) and deactive the "ITP Override" or "TLM Override" section. AVO will then allow you to change values. Please be aware of potential conflicts between the mods.~

## 04 How to override settings blocked by IPT and TLM
Obsolete with 1.9.3
~If user needs to override Improved Public Transport (IPT) and Transport Line Manager (TLM) settings for editing all values in Advanced Vehicle Options, go to the [Mod Option Panel](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/01-Mod-Panel-Options) and deactivate the related checkbox. Go back to the vehicle and start editing, but be aware of potential conflicts on the values.~

## 05 Game spawns disabled vehicles 
The game itself (via the Cities:Skylines Transport Line manager) and mods like Improved Public Transport, Transport Line Manager or Service Vehicle Selector can still spawn disabled vehicles. This is intended behavior. Use these settings to configure which vehicles you want to spawn instead.

As of today, this affects the following vehicles: Blimps, Bus, Trolleybus, Tram, Monorail and Metro. For other vehicles AVO should work as expected.

Read [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.05-Vehicle-Settings) more information on this issue.

Learn [here ](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/03-Tutorial-Transport-Lines) how to set up Transport Lines in the Cities:Skylines Transport Line manager.

## 06 Where can the Configuration File be found ?
The location of the configuration file is cover in the section [Vehicle Configuration](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.06-Vehicle-Configuration).

## 07 Conflicting mods
Certain mods may conflict settings or the intended behaviour of Advanced Vehicle Options. If you find a mod, which overrides the functionality of Advanced Vehicle Options, please post a comment oN Steam Workshop or here under issues. 

Before posting, please make sure to...
1. Run an audit with [Mod Compatibility Checker on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2034713132) and check on potential incompatibilities
2. Disable all mods and only run a game with Advanced Vehicle Options
3. Step by step enable other mods and check, if the issue shows up.

In the past, mods concerning traffic control have shown incompatibilities, like More Vehicles, Improved Public Transport, Transport Lines Manager (all mentioned are fixed). Therefore it is very likely, that such kind of mods may cause a conflict.

## 08 Asset Category Issues: Vehicle shows in a wrong category
The vehicle asset author must assign a "service" and a "subservice" property in the ItemClass-Structure of the asset's VehicleInfo-Object. If the author has assigned a wrong property (e.g. the idea is to have a "farming" vehicle and by mistake the "oil" property is assigned), the asset will not show in "Farming", but in "Oil".

If the author has a two-part asset like a truck engine and a truck trailer, and does this mistake for the trailer, same issue happens; truck engine shows in "Farming", the trailer in "Oil". Unfortunately, this mod cannot fix such wrong asset category assignments. If you encounter such issue, this would be worth a comment towards the vehicle asset author.

Read here for [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.01-Vehicle-Categories) for corrective actions.

## 09 Savegame Compatibility
This mod can be safely removed without impact on the savegame. The AVO setting is kept inside the save file but will not cause any harm.

## 10 User awareness on disabling vehicles
Some of the Industry DLC vehicles do not have a dedicated service assignment (e.g. Farming or Mining). For the moment this affects the Delivery Truck, the Delivery Truck with Trailer, the Delivery Van and the Livestock Truck with Trailer.

Do not deactivate these vehicles from spawning, as your own placed industries will never spawn any vehicle. The community needs to develop alternate vehicles with correct vehicle service, so that these vehicles can be replaced in future.

***

### [Go back to the Home page](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki)