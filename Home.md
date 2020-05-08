### Advanced Vehicle Options Introduction

![](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Artwork/mini%20avo%20p0.png)

Advanced Vehicle Options is a mod for Cities Skylines that allows the user to customize various options for all vehicles used inside the game. The mod allows changes to build-in vehicles (standard assets) and workshop vehicles.
***
**Advanced Vehicle Options can control:**
* Maximum Speed                                       
* Acceleration / Brake / Turning
* Springs / Dampers
* Lean / Nod Multiplier
* Color Variations                                    
* Enable / Disable spawning for vehicles              
* Replacing last carriage of trains with engine
* Capacity 
* Special Properties                                     

Limitations to certain paramaters will apply, if there are mods installed, which take also control over these paramaters. In this case, AVO will disable the functionality and gives the priority to this mod.

See Advanced Vehicle Options Mod Option settings for more details on compatibility.

**Savegame compatibility information**<br />
This mod can be safely removed without impact on the savegame. The AVO vehicle data is kept inside the save file but will not cause any harm, if Advanced Vehicle Options is not active.

***
### FAQ and Troubleshooting
Read the FAQ section of this Wiki [here](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/00-FAQ-&-Troubleshooting).
***

### History
**CS-AdvancedVehicleOptions 1.9.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(May 10, 2020)**<br /><br />
**Changed:** Section for Configuration now called "Actions for Vehicle Configuration".<br />
**New:** Button for Reset full configuration / all customized settings<br />
**New:** Export now reports back, where the configuration file is located<br />
**Changed:** Section "Remove Vehicles" now called "Actions For + Vehicle Type".<br />
**Changed:** "Restore Default" is now "Default Values" for a vehicle type. Moved down to Remove Driving & Parked section.<br /><br />
**New:** Button for accessing directly the Cities Skylines Transport Line Overview panel instead of informing that "Spawning is controlled by Cities Skylines, IPT or TLM". User can now directly open the Line Overview and change the desired vehicle.<br />
**New:** Small help buttion sending the user to a new section for Spawning Explanation.<br /><br />
**New:** Full support for Fishing<br />
**Change:** Capacity description label will be adapted to what kind of vehicle it is, eg. Public transport will show Passenger while Industry shows Cargo and Postal Service reflects Mail.<br /><br />
**New:** Support for enhanced vehicle properties (eg. pumping rate, travel distance, criminal rate, fishing rate and more)<br />
**Change:** Capacity description label will be adapted to what kind of vehicle it is, eg. Public transport will show Passenger while Industry shows Cargo and Postal Service reflects Mail.<br /><br />
**New:** When pressing SHIFT on the location tag, AVO will directly zoom to the next available vehicle. If SHIFT is not pressed, it will only center to the next available vehicle.<br /><br />
**New:** Remove the currently located vehicle <br /><br />
**Change:** AVO will no longer block setting changes, if Improved Public Transport or Transport Lines Manager are present. Instead it will color shared fields in red to warn the user, that this may result in compatibility issues.<br /><br />
**Change:** AVO will no longer allow to disable "Bus trailers" from the trailer itself. Reason for that is that the bus trailer is a re-assigned industrial vehicle. However, disabling the main vehicle will disable also the trailer.<br /><br />
**Change:** Compatibility settings will be only displayed, if the related mod is installed and active (Vehicle Color Extender, IsBigVehicle). <br />
**Removed:** Checkbox Options for Improved Public Transport and Transport Lines Manager have been removed.<br />
**New:** Settings for warnings (triggered by Improved Public Transport and Transport Lines Manager) activate/deactive the red color coding in shared data fields.<br /><br />
**New:** Option for display speed units Miles per Hour or Kilometer per Hour
**New:** Experimental -- Mod support NoBigTruck created by MacSergey using the "IsLargeVehicle" flag. You need the mod  NoBigTruck installed to make this work. If a vehicle is flagged as "Large Vehicle" the IsBigTruck mod should not send this vehicle to small buildings. Please contact MacSergey for any issues, AVO only sets the flag.<br /><br />
Subscribe to the NoBigTruck mod [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2069057130)<br /><br />
<br /><br />

### History
**CS-AdvancedVehicleOptions 1.9.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Apr 11, 2020)**

Change the Mod Option Panel
- Compatibility : If TLM is present and active, disable some vehicle parameters; can be turned off, default setting: ON
- Compatibility : If IPT is present and active, disable some vehicle parameters; can be turned off, default setting: ON
<br /><br />
Note: Disabling the option will make the values for editing available, however, the Spawn Control for Bus, Trolley Bus, Metro, Tram and Monorail is still under control of the game, TLM or IPT. The vehicles must be configured in the respective transport line managers.

Lean Modifier and Nod Mulltiplier are not saved if zero or negative value. Now remembers and loads values properly (eg. for trains or helicopters).

Trolley Bus to show next to Bus and Intercity Bus
<br /><br />

**CS-AdvancedVehicleOptions 1.9.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Apr 11, 2020)**

Adds compatibility patches to the game (vehicle spawning), ITP/TLM (vehicle spawning, vehicle parameters), Vehicle Color Expander (coloring parameters).

Adds compatibility for game controlled vehicle spawning (Hide Spawn option for game controlled vehicles (eg bus); if vehicle spawning is controlled by game, the vehicle will always be turned on (even if it was disabled before)

New Options are visible in the Mod Option panel of Cities Skylines.
- Game Balancing : Hide capacity value for vehicles without passenger/cargo capacity; can be turned off, default setting: ON
- Compatibility : If Color Vehicle Expander is present and active, disable Coloring; cannot be turned off, default setting: ON
- Compatibility : If TLM is present and active, disable some vehicle parameters; cannot be turned off, default setting: ON
- Compatibility : If IPT is present and active, disable some vehicle parameters; cannot be turned off, default setting: ON

New Category for Intercity Bus

Support for categorizing properly Bus trailers. SteamID config file 09-Apr-2020 for 1.9.1.

Hiding GUI works again

Added Mod Option Panel links to Wiki and Log directory
<br /><br />

**CS-AdvancedVehicleOptions 1.9.0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Mar 29, 2020)**

Added new vehicle categories for new DLC Sunset Harbor

Compatibility towards More Vehicles, no more cargo train issues

***

### Directory
[FAQ - Good to know - Read before asking](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/00-FAQ)<br />
[Chapter 1 - Advanced Vehicle Options - Cities Skylines Mod Option Panel settings](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/Mod-Panel-Options)<br />
[Chapter 2 - Advanced Vehicle Options - General Settings](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview)<br />
[Tutorial - Setting up Transport Lines](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/03-Tutorial-Transport-Lines)

***
_Advanced Vehicle Options_ is available for subscription on [Steam Workshop for Cities:Skylines ](https://steamcommunity.com/sharedfiles/filedetails/?id=1548831935).