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

Limitations to certain paramaters will apply, if there are mods installed, which take also control over these paramaters. In this case, AVO will disable the functionality and gives the priority to this mod.

See Advanced Vehicle Options Mod Option settings s for more details on compatibility.

***

### History
**CS-AdvancedVehicleOptions 1.9.1**
This version is 1.9.1, tested in a limited environment only. Adds compatibility patches to the game (vehicle spawning), ITP/TLM (vehicle spawning, vehicle parameters), Vehicle Color Expander (coloring parameters).

New Options are visible in the Mod Option panel of Cities Skylines.
- Game Balancing : Hide capacity value for vehicles without passenger/cargo capacity; can be turned off, default setting: ON
- Compatibility : Hide Spawn option for game controlled vehicles (eg bus); cannot be turned off, default setting: ON
- Compatibility : If Color Vehicle Expander is present and active, disable Coloring; cannot be turned off, default setting: ON
- Compatibility : If TLM is present and active, disable some vehicle parameters; cannot be turned off, default setting: ON
- Compatibility : If IPT is present and active, disable some vehicle parameters; cannot be turned off, default setting: ON

Compatibility logic - if vehicle spawning is controlled by game, the vehicle will always be turned on (even if it was disabled before)

New Category for Intercity Bus

Support for categorizing properly Bus trailers. SteamID config file 09-Apr-2020 for 1.9.1.

Hiding GUI works again

**CS-AdvancedVehicleOptions 1.9.0**

This version is 1.9.0, tested in a limited environment only. Last changes include a new logo (yeah) und the change of the namespace for the mod. This should stop annyoing messages when user are still subscribed to the original one. 

- Issue on load: Still error messages when opening an existing savegame (one time only due to exception on loading values)
- Added new vehicle categories for new DLC Sunset Harbor
- Compatibility towards More Vehicles, no more cargo train issues

***

### Directory
[Page 1 - Advanced Vehicle Options - Cities Skylines Mod Option Panel settings](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/Mod-Panel-Options)
[Page 2 - Advanced Vehicle Options - General Settings](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki/02-General-Overview)