### Advanced Vehicle Options - General Overview

Click to the Advanced Vehicle Option button on the main Cities:Skylines toolbar to access the Gameplay Panel.

![Main Toolbar Button](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_toolbar.png)

This is the General Gameplay Panel. Each section of the panel will be explained below.

![General Mod Overview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_general_overview_avo.png)

***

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
* Maintenance
* Postal Service
* Bus, Intercity Bus, Taxi, Metro, Tram, Monorail, Cable Car, Trolley Bus
* Train - Cargo, Train - Passenger
* Ship - Cargo, Ship - Cruise, Ship - Ferry
* Plane - Cargo, Plane - Passenger, Local Air Traffic
* Tourism & Tours
* Launch Site, Natural

If a vehicle is not categorized properly, please use this [Issue Logger](https://github.com/CityGecko/CS-AdvancedVehicleOptions/issues/19) to report them.

### Available Vehicles
The Available Vehicle list will show all vehicles sorted into the selected category.

This list is populated with the following logic: First, all stock vehicle assets are listed in alphabetical order. Second, all subscribed workshop vehicle assest are listed in alphabetical order. All workshop assest will show the Steam logo. If a user clicks to the Steam logo, Advanced Vehicle Options will open the selected assets Steam Workshop page.

![Available Vehicle List](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_vehicle_list.png)

If a vehicle is not categorized properly, please use this [Issue Logger](https://github.com/CityGecko/CS-AdvancedVehicleOptions/issues/19) to report them.

### Vehicles Search
Advanced Vehicle Options allows to search for vehicles by name. Simply locate the search box and start typing.
![Search Box](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_search.png)
In the below example the user is searching for the text "ford". The result is directly shown in the Available Vehicles list. The result sorting logic is always alphabetical and category.
![Search Box Usage](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_search_overview.png)

### Vehicle Preview
Advanced Vehicle Options will show a preview of the selected vehicle.

The preview model can be rotated by click&hold into the preview picture and moving the mouse to left or right. The preview model can be also be resized by positioning over the preview and using the mouse wheel.

![Preview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_preview.png)

### Vehicle Locator
Advanced Vehicle Options can help to find spawned vehicles of the selected type. Click the blue position flag in the preview and Cities:Skylines will cycle through the existing vehicles of the selected type on the map. Each vehicle is displayed on the world map with a blue position flag.

![Locate Vehicles](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_locator.png)

### Vehicle Settings

![Max Speed](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_max_speed.png)

![Accelaration-Brake-Turning](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_accellaration_brake_turning.png)

![Springs-Dampers](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_springs_dampers.png)

![Lean-Nod](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_lean_nod.png)

![Colors](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_color.png)

![Color-Picker](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_color_picker.png)

![Color-VCX](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_vcx.png)

![Spawn Control](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_spawn.png)

![Combatibility](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_general_overview_compatibility.png)

![Capacity](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_capacity.png)

![Restore](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_restore.png)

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
