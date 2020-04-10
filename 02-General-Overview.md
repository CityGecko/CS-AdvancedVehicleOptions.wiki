### Advanced Vehicle Options - General Overview

Click to the Advanced Vehicle Option button on the main Cities:Skylines toolbar to access the Gameplay Panel.

![Main Toolbar Button](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_toolbar.png)

This is the General Gameplay Panel. Each section of the panel will be explained below.

![General Mod Overview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_general_overview_avo.png)

### Vehicle Categories
All vehicles in Cities:Skylines are categorized by the game itself. Advanced Vehicle Options will read the category and sort the vehicles, the user can select one of the categories to narrow down the results in the **Available Vehicles** list.

Click to the category for selection and use your mouse wheel to scroll up and down.

![Vehicle Categories Overview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_categories_overview_small.png)

The following categories are currently maintained in Advanced Vehicle Options:

* All Vehicles
* Citizen - Cars, Citizen - Bicycle
* Industry - Forestry, Industry - Farming, Industry - Ore, Industry - Oil, Industry - Fishing, Industry - Delivery, Industry - Factories
* Police, Prison 
* Fire Safety, Disaster Response
* Healthcare, Deathcare
* Garbage, Waste Transfer
* Maintenance, Postal Service
* Bus, Intercity Bus, Taxi, Metro, Tram, Monorail, Cable Car, Trolley Bus
* Train - Cargo, Train - Passenger
* Ship - Cargo, Ship - Cruise, Ship - Ferry
* Plane - Cargo, Plane - Passenger, Local Air Traffic
* Tourism & Tours
* Launch Site, Natural

### Available Vehicles

### Vehicles Search

### Vehicle Locator

### Vehicle Preview

### Vehicle Settings

### Vehicle Configuration
The buttons _Export_ and _Import_ allow to Save (exporting into a XML file) and Restore (importing from a XML file) the configuration. The configuration file is named _AdvancedVehicleOptionsUID.xml_ and can be found in the directory [SteamFolder]\SteamApps\common\Cities_Skylines\. 

The configuration can be exported / imported at any time during the game.

![Configuration Export Import](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_export_import.png)

When starting a new game, Advanced Vehicle Options will load the settings from the configuration file. If no configuration file is available, all vehicles are activated and standard asset settings are applied.

If loading an existing game, Advanced Vehicle Options will load the settings from the savegame. 

**Compatibility Info:** there has been a change in the data structure from version 1.8.5 to 1.9.0. Old savegames will always take over the settings from that savegame or configuration file. Please see [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/issues/20) for a workaround.

### Clear Vehicles Control
Remove existing vehicles of the selected vehicle type from the map by clicking the buttons _Driving_ and _Parking_. A click to _Driving_, the game will remove all the vehicles of this type currently driving on the map, while a click to _Parking_, all vehicles of this type currently parked on the map will be removed.

![Remove Driving Parking](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_remove_driving_parking.png)

Removing vehicles can not be reversed, but as long as the vehicle type is not disabled in the **Available Vehicles** list, the vehicles of this type will respawn.


***

### [Go back to the Home page](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki)
