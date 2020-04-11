# Good to know - Read before asking
## 01 Audit Cities:Skylines with the Mod Compatibility Checker
Before asking any questions in the comment section, it is highly recommended to subscribe to the Mod Compatibility checker and review the created log. It will help you to eliminate incompatibilities between installed mods.

[Mod Compatibility Checker on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2034713132)

## 02 Game spawns disabled vehicles
The game itself (via the Cities:Skylines Transport Line manager) and mods like Improved Public Transport, Transport Line Manager or Service Vehicle Selector can still spawn disabled vehicles. This is intended behavior. Use these settings to configure which vehicles you want to spawn instead.

As of today, this affects the following vehicles: Blimps, Bus, Trolleybus, Tram, Monorail. For other vehicles AVO should work as expected.

Read [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.05-Vehicle-Settings) more information on this issue.

Learn [here ](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/03-Tutorial-Transport-Lines) how to set up Transport Lines in the Cities:Skylines Transport Line manager.

## 03 Asset Category Issues: Vehicle shows in a wrong category
The vehicle asset author must assign a "service" and a "subservice" property in the ItemClass-Structure of the asset's VehicleInfo-Object. If the author has assigned a wrong property (e.g. the idea is to have a "farming" vehicle and by mistake the "oil" property is assigned), the asset will not show in "Farming", but in "Oil".

If the author has a two-part asset like a truck engine and a truck trailer, and does this mistake for the trailer, same issue happens; truck engine shows in "Farming", the trailer in "Oil". Unfortunately, this mod cannot fix such wrong asset category assignments. If you encounter such issue, this would be worth a comment towards the vehicle asset author.

Read here for [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.01-Vehicle-Categories) for corrective actions.

## 04 Savegame Compatibility
This mod can be safely removed without impact on the savegame. The AVO setting is kept inside the save file but will not cause any harm.

## 05 User awareness on disabling vehicles
Some of the Industry DLC vehicles do not have a dedicated service assignment (e.g. Farming or Mining). For the moment this affects the Delivery Truck, the Delivery Truck with Trailer, the Delivery Van and the Livestock Truck with Trailer.

Do not deactivate these vehicles from spawning, as your own placed industries will never spawn any vehicle. The community needs to develop alternate vehicles with correct vehicle service, so that these vehicles can be replaced in future.

***

### [Go back to the Home page](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki)