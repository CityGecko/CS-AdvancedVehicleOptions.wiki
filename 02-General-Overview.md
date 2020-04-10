### Advanced Vehicle Options - General Overview

Click to the Advanced Vehicle Option button on the main Cities:Skylines toolbar to access the Gameplay Panel.

![Main Toolbar Button](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_toolbar.png)

This is the General Gameplay Panel. Each section of the panel will be explained below.

![General Mod Overview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_general_overview_avo.png)

Jump to: [Vehicle Categories](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#vehicle-categories) - [Available Vehicles List](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#available-vehicles) - [Vehicle Search](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#vehicles-search) - [Vehicle Preview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#vehicle-preview) - [Vehicle Locator](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#vehicle-locator) - [Vehicle Settings](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#vehicle-settings) - [Configuration](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#vehicle-configuration) - [Clear Vehicle Control](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview/_edit#clear-vehicles-control)

***

### Vehicle Categories
All vehicles in Cities:Skylines are categorized by the game itself. Advanced Vehicle Options will read the category and sort the vehicles, the user can select one of the categories to narrow down the results in the **Available Vehicles** list.

Click to the category for selection and use your mouse wheel to scroll up and down.

![Vehicle Categories Overview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_categories_overview_small.png)

The following categories are currently maintained in Advanced Vehicle Options:

* All Vehicles
* Citizen - Motor Vehicles, Citizen - Bicycle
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

***

### Available Vehicles
The Available Vehicle list will show all vehicles sorted into the selected category.

This list is populated with the following logic: First, all stock vehicle assets are listed in alphabetical order. Second, all subscribed workshop vehicle assest are listed in alphabetical order. All workshop assest will show the Steam logo. If a user clicks to the Steam logo, Advanced Vehicle Options will open the selected assets Steam Workshop page.

![Available Vehicle List](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_vehicle_list.png)

If a vehicle is not categorized properly, please use this [Issue Logger](https://github.com/CityGecko/CS-AdvancedVehicleOptions/issues/19) to report them.

***

### Vehicles Search
Advanced Vehicle Options allows to search for vehicles by name. Simply locate the search box and start typing.
![Search Box](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_search.png)

In the below example the user is searching for the text "ford". The result is directly shown in the Available Vehicles list. The result sorting logic is always alphabetical and category.

![Search Box Usage](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_search_overview.png)

***

### Vehicle Preview
Advanced Vehicle Options will show a preview of the selected vehicle.

The preview model can be rotated by click&hold into the preview picture and moving the mouse to left or right. The preview model can be also be resized by positioning over the preview and using the mouse wheel.

![Preview](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_preview.png)

***

### Vehicle Locator
Advanced Vehicle Options can help to find spawned vehicles of the selected type. Click the blue position flag in the preview and Cities:Skylines will cycle through the existing vehicles of the selected type on the map. Each vehicle is displayed on the world map with a blue position flag.

![Locate Vehicles](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_locator.png)

***

### Vehicle Settings
This section explains the settings for the vehicles. Most of them are self-explanatory, some needs additional information to understand, what Advanced Vehicle Options does.

**Maximum Speed** - Setting defines the maximum speed a vehicle can go. Positive values only.

![Max Speed](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_max_speed.png)

**Accelaration / Brakes / Turning** - Settings define, how fast a vehicle will accelarate, how quick the vehicle will stop and the how fast the vehicle will turn around. Positive values only.

![Accelaration-Brake-Turning](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_accellaration_brake_turning.png)

**Springs / Dampers** - Settings defines, how "jumpy" a vehicle will behave in curves. Use slight decimal changes only, high values will make the vehicle go crazy. Positive values only.

![Springs-Dampers](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_springs_dampers.png)

**Lean / Nod Multiplier** - Settings defines, how much a vehicle will tilt when turning or in curves. Use slight decimal changes only, high values will make the vehicle go crazy. Positive values only.

![Lean-Nod](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_lean_nod.png)

**Color Variations** - Choose up to four colors, in which the selected vehicle can spawn. Disable the checkbox, if vehicle shall use the asset standards. If you want only one color, set all colors to the same value. Use hex values in the textfields to define unique colors. Here is a link to [HTML Color Codes](https://htmlcolorcodes.com/).

![Colors](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_color.png)

An alternative to the direct hex value entry is to use the color picker. Simply click to the color box in front to open the color picker.

![Color-Picker](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_color_picker.png)

_**Compatibility Info: Vehicle Colors**<br />_
_If the mod [Vehicle Color Expander](https://steamcommunity.com/sharedfiles/filedetails/?id=1818462177) is used, Advanced Vehicle Options will disable the color selection functionality and gives the color selection priority to Vehicle Color Expander._

![Color-VCX](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_vcx.png)

**Allow this vehicle to spawn** - This setting controls, if a certain vehicle type shall be spawned by Cities:Skylines. If disabled, the selected vehicle will no longer spawn in the game.

![Spawn Control](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_spawn.png)

_**Compatibility Info: Vehicle Spawning**<br />_
_Cities Skylines has taken over the spawn capability for selected public transport vehicles. This includes at the time of game version 1.13.0-f8 (Sunset Harbor) the following vehicles: Bus, Trolley Bus, Tram, Monorail and Blimps. Advanced Vehicle Options will disable the spawn control for these vehicles, giving the priority to Cities:Skylines._

_If the mods [Improved Public Transport (by BloodyPenguin)](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676) or [Transport Lines Manager (by Klyte)](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991) are subscribed and activated in the Content Manager, Advanced Vehicle Options will disable the spawn control for these vehicles, capacity and maximum speed settings, giving the priority to Improved Public Transport (IPT) or Transport Lines Manager (TLM).

Advanced Vehicle Manager will display the deactivation of these settings as per below screenshot._

![Combatibility](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_general_overview_compatibility.png)

**Capacity** - Defines the passenger or cargo capacity for the selected vehicle. If the Game Balancing option is activated, the capacity shown can be for Fire Engines the firefighting rate, for Police vehicles the crime rate and for Maintenance vehicles the maintenance rate. 

![Capacity](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_capacity.png)

**Restore default** - This button will restore all settings to the standard asset settings.

![Restore](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_restore.png)

***

### Vehicle Configuration
The buttons _Export_ and _Import_ allow to Save (exporting into a XML file) and Restore (importing from a XML file) the configuration. The configuration file is named _AdvancedVehicleOptionsUID.xml_ and can be found in the directory [SteamFolder]\SteamApps\common\Cities_Skylines\. 

The configuration can be exported / imported at any time during the game.

![Configuration Export Import](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_export_import.png)

When starting a new game, Advanced Vehicle Options will load the settings from the configuration file. If no configuration file is available, all vehicles are activated and standard asset settings are applied.

If loading an existing game, Advanced Vehicle Options will load the settings from the savegame. 

**Compatibility Info:** there has been a change in the data structure from version 1.8.5 to 1.9.0. Old savegames will always take over the settings from that savegame or configuration file. Please see [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/issues/20) for a workaround.

***

### Clear Vehicles Control
Remove existing vehicles of the selected vehicle type from the map by clicking the buttons _Driving_ and _Parking_. A click to _Driving_, the game will remove all the vehicles of this type currently driving on the map, while a click to _Parking_, all vehicles of this type currently parked on the map will be removed.

![Remove Driving Parking](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_option_remove_driving_parking.png)

Removing vehicles can not be reversed, but as long as the vehicle type is not disabled in the **Available Vehicles** list, the vehicles of this type will respawn.


***

### [Go back to the Home page](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki)
