#Good to know - Read before asking
## 01 Audit Cities:Skylines with the Mod Compatibility Checker
Before asking any questions in the comment section, it is highly recommended to subscribe to the Mod Compatibility checker and review the created log. It will help you to eliminate incompatibilities between installed mods.

[Mod Compatibility Checker on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2881031511)

## 02 Savegame does not load anymore
Sometimes it happens, that a savegame cannot be loaded and the Simulation Manager fails. Even if this is not an AVO problem, there is a possibility to recover a savegame. For this, it is highly recommended to always play with the [Loading Screen Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2858591409).

Activate the below options in the Loading Screen Mod option panel. This will reset any vehicles on the map and re-initalize the traffic simulation.

![](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_lsm.png)


## 03 Game spawns disabled vehicles 
The game itself (via the Cities:Skylines Transport Line manager) and mods like Improved Public Transport, Transport Line Manager or Service Vehicle Selector can still spawn disabled vehicles. This is intended behavior. Use these settings to configure which vehicles you want to spawn instead.

As of today, this affects the following vehicles: Blimps, Bus, Trolleybus, Tram, Monorail and Metro. For other vehicles AVO should work as expected.

Read [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.06-Vehicle-Spawning) more information on this issue.

Learn [here ](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/03-Tutorial-Transport-Lines) how to set up Transport Lines in the Cities:Skylines Transport Line manager.

## 04 City Service Buildings only spawn Vanilla vehicles
Colossal Order has added for all Service Buildings a vehicle selection dropdown box. This dropdown box has a starting value for the vanilla vehicle associated with this Service Building; this means, that the Police Station will spawn as default always the vanilla police cruiser. It is required to select the "Random" option instead of the "Police Car" or any other selected vehicle. Cities: Skylines will override any settings in AVO, if the Service Building is not set to "Random".

Solution: 
1. Open the Service Building, locate the Dropdown
![](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_trouble_select_1_vanilla.png)
2. Click to Drop Down, select "Random" (showing the dice symbol)
![](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_trouble_select_2_random.png)

## 05 Where can the Configuration File be found ?
The location of the configuration file is cover in the section [Vehicle Configuration](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.06-Vehicle-Configuration).

## 06 Conflicting mods
Certain mods may conflict settings or the intended behaviour of Advanced Vehicle Options. If you find a mod, which overrides the functionality of Advanced Vehicle Options, please post a comment oN Steam Workshop or here under issues. 

Before posting, please make sure to...
1. Run an audit with [Mod Compatibility Checker on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2034713132) and check on potential incompatibilities
2. Disable all mods and only run a game with Advanced Vehicle Options
3. Step by step enable other mods and check, if the issue shows up.

In the past, mods concerning traffic control have shown incompatibilities, like More Vehicles, Improved Public Transport, Transport Lines Manager (all mentioned are fixed). Therefore it is very likely, that such kind of mods may cause a conflict.

## 07 Asset Category Issues: Vehicle shows in a wrong category
The vehicle asset author must assign a "service" and a "subservice" property in the ItemClass-Structure of the asset's VehicleInfo-Object. If the author has assigned a wrong property (e.g. the idea is to have a "farming" vehicle and by mistake the "oil" property is assigned), the asset will not show in "Farming", but in "Oil".

If the author has a two-part asset like a truck engine and a truck trailer, and does this mistake for the trailer, same issue happens; truck engine shows in "Farming", the trailer in "Oil". 

AVO will try to read out the ItemClass of the truck engine and re-assign it to the truck trailer. This should solve the issue temporary, at least the vehicles will be shown in the correct categories.

Read here for [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02.01-Vehicle-Categories) for corrective actions.

## 08 Service Vehicle Selector (SVS2) shows wrong Stand Types
This is an issue with SVS2 as the list of vehicles is not updated by SVS2 after AVO changes the Stand Type. SVS2 needs to be updated.

## 09 Savegame Compatibility
This mod can be safely removed without impact on the savegame. The AVO setting is kept inside the save file but will not cause any harm.

## 10 User awareness on disabling vehicles
Some of the Industry DLC vehicles do not have a dedicated service assignment (e.g. Farming or Mining). For the moment this affects the Delivery Truck, the Delivery Truck with Trailer, the Delivery Van and the Livestock Truck with Trailer.

Do not deactivate these vehicles from spawning, as your own placed industries will never spawn any vehicle. The community needs to develop alternate vehicles with correct vehicle service, so that these vehicles can be replaced in future.

The same applies to every vehicle type: keep at least one vehicle of each **vehicle class** active. Read the next section for what a vehicle class is and what AVO shows when you are about to disable the last one.

## 11 "Warning: No vehicle of a vehicle class active" - vehicle classes
**Short version:** If AVO shows _"Warning: No vehicle of a vehicle class active"_ and asks _"Disable this vehicle anyway?"_, you are about to disable the last vehicle the game can use for a certain purpose. Answer **No** unless you have a replacement asset, or you really want the game to stop using this kind of vehicle.

### What is a vehicle class?
AVO sorts vehicles into categories for display (e.g. "Citizen", "Police"). The game itself does not pick vehicles by these categories but by its own **vehicle class**. A vehicle class is defined by three values of the asset:

| Value | Meaning | Example (electric cars) |
|---|---|---|
| Service | Which part of the city the vehicle belongs to | Residential |
| Sub-Service | The more specific type | Low Residential Eco |
| Level | A sub-type within the same service; the game uses it e.g. for cars vs. campers, or trucks of different sizes. It has nothing to do with building levels or upgrades. | Level 1 |

AVO shows the class in brackets in the list of affected vehicles, e.g. `1 - (Low Residential Eco - Level1)`.

Some services additionally ask for a **vehicle type**: a fire station asks for a car of the fire department class, a fire helicopter depot for a helicopter of the same class. AVO checks class and type together, so disabling all fire trucks (`Fire Department Vehicle`) triggers the warning even if the fire helicopter (`Fire Helicopter`) is still enabled - and vice versa. If vehicles of different types share exactly the same class name, AVO adds the type to tell them apart, e.g. `- Car` or `- Helicopter`.

Disabling all vehicles of a higher level is usually fine: the game then uses the vehicles of the next lower level of the same class. Example: if all camper vans (Low Residential - Level 2) are disabled, tourists who wanted a camper arrive with a normal car. AVO does not warn in this case.

One AVO category can contain several vehicle classes, for example:
* **Citizen**: normal cars (Low Residential - Level 1), electric cars (Low Residential Eco - Level 1), campers and camper trailers (Low Residential - Level 2)
* **Police**: police cars (Police Department Vehicle) and police helicopters (Police Helicopter)

AVO already shows some classes as separate categories (e.g. prison vans in "Prison", hearses in "Deathcare"), but not all. That is why a category can still have enabled vehicles while one class inside it is completely empty.

### What happens if a class is empty?
When the game needs a vehicle of an empty class, it gets **none**. The vehicles of this class cannot be used by the game at all, and the simulation is affected:
* **Citizen and tourist vehicles** (Residential): the citizens and tourists who would have used this vehicle walk or take public transport instead. Example: disabling all four "Electric Car Edison" assets **and** the "Personal Electric Transport Ride" empties the electric car class.
* **Service vehicles**: buildings and services that need this vehicle cannot send it out - e.g. a police helicopter depot without police helicopters. Requests pile up and the service does not work as intended.
* Up to AVO 1.9.15 an empty electric car class could also lead to a **NullReferenceException** caused by tourists arriving by car (a missing check in the game). Since 1.9.16 AVO catches this case and writes the reason to the log.

### What AVO shows
The message is the same when you disable a vehicle and when a game is loaded:

```
Warning: No vehicle of a vehicle class active

No vehicle of this vehicle class is enabled anymore. Citizens and tourists who would use it
will walk or take public transport instead. To keep this vehicle type in your city, enable
at least one vehicle of this class or subscribe to replacement assets.

Affected vehicles:

1 - (Low Residential Eco - Level1)
Electric Car Edison Model 5, Electric Car Edison Model K, Electric Car Edison Model W,
Electric Car Edison Model Z, Personal Electric Transport Ride
```

For service vehicles the second paragraph explains that buildings cannot send out vehicles of this type. If several classes are affected, they are numbered 1, 2, 3, ...

* **When you disable the last vehicle of a class:** the message ends with the question _"Disable this vehicle anyway?"_. **No** keeps the vehicle enabled, **Yes** disables it.
* **When a game is loaded:** every class that has no enabled vehicle because of your AVO settings is written to the log (`output_log.txt`, line starting with `Advanced Vehicle Options: vehicle class ...`). If the option to validate services on load is active, the message is also shown in a window.

### What to do
* Keep at least one vehicle of each class enabled, or
* subscribe to replacement assets of the same class (for example alternative electric cars) and enable them, before disabling the vanilla vehicles.

***

### [Go back to the Home page](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki)