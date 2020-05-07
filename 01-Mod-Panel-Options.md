### Cities Skylines Mod Option Panel settings

This is the Mod Option Panel. It can be accessed from the Game main menu, click to Content Manager and then choosing "Mods" in the left section. Pick Advanced Vehicle Options to display the options.

![Option Panel](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options.png)

***

### **Section "General Settings"**

This sections controls settings, which do not have an impact to the gameplay. The section also shows the current release number of Advanced Vehicle Options.

![General Settings](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_general_settings.png)

* **Disable debug messages logging**<br />
If selected, the mod mill not log any of its activity to the output_log.txt. This file is the Cities Skylines game log located under <steampath>\steamapps\common\Cities_Skylines\Cities_Data and can help to detect potential conflicts / problems. If everything is working fine, activate this setting. Default setting is "deactivated".

* **Hide the User interface**<br />
If selected, the mod will hide the toolbar menu button and release space to other mods, which may need the space in the toolbar. If you do not want to change any vehicle properties anymore, active this setting. Default setting is "deactivated".

* **Disable warning for no available services at map loading**<br />
If selected, the mod will no longer raise a warning, if the user have a category, where no vehicle is active. For example, if you deactive vehicle spawning for all police cars, the game will no longer spawn any police car. This will have a heavy impact on your city, therefore the game will warn the user, that no service vehicle will be active for this category. Default setting is "deactivated".

***

### **Section "Gameplay and Balancing"**

![Game Balancing Options](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_game_balancing.png)
 
* Display Miles per Hour (mph) instead of Kilometer per Hour (km/h): Changes the displayed unit of speed used in Advanced Vehicle Options. Speed units will also be converted from km/h to mph by using a conversion rate of 1,609344.
  
  _This setting is purely cosmetic and will not have an impact on the gameplay._

* Enable capacity values for non-cargo and non-passenger vehicles: Certain vehicles have instead a cargo load or passenger capacity value a specific value for the intended task:

  - Fire Engines have a Firefighting Rate capacity; with a higher rate, fires will be extinguished faster (and vice versa)
  - Police Cars have a Crime Rate capacity; with a higher rate, the crime in the neighborhood will be decreased (and vice versa)
  - Maintenance Vehicles have a Maintainence Rate capacity; with a higher rate, the maintainence is more efficent (and vice versa)

  _All changes in the vehicle settings have an impact on the game balance, thus it is not recommended to change these values. Default setting is "deactivated"._

***

### **Section "Compatibility"**

This sections controls the behaviour of Advanced Vehicle Options, when it detects, that there are other mods installed, which interfere with the vehicle settings. In this case, user will be warned with colors or the priority for changing settings will be given to the additional mod and the internal capability is disabled.

Each setting will inform you, if a certain mod is installed and activated in the Content Manager.

![Compatibility Options](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_compatibility.png)

* [**Display Compatibility Warnings**](https://steamcommunity.com/sharedfiles/filedetails/?id=1818462177)<br />
If the mods [Improved Public Transport](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676)

mod is installed, it will take over the vehicle color settings from Advanced Vehicle Options. Colors for vehicles can not longer be defined by AVO.<br /><br />
Setting is permanent and cannot be disabled by the user. Deactivate or uninstall _Vehicle Color Expander_ in the Content Manager to regain control. 

* [**Transport Lines Manager**](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991)<br /> 
If this mod is installed, it will take over the the capacity and the spawn control settings from Advanced Vehicle Options. Some vehicle settings can not longer be defined by AVO. <br /><br />
Setting can be disabled by the user to override; be aware of potential conflicts. Deactivate or uninstall the _Transport Lines Manager_ in the Content Manager to regain control. 

* [**Improved Public Transport**](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676)<br />
If this mod is installed, it will take over the the capacity, the maximum speed and the spawn control settings from Advanced Vehicle Options. Some vehicle settings can not longer be defined by AVO. <br /><br />
Setting can be disabled by the user to override; be aware of potential conflicts. Deactivate or uninstall _Improved Public Transport_ in the Content Manager to regain control. 
<br /><br />
_Compatibility Info: Vehicle Spawning_<br />
_Cities Skylines has taken over the spawn capability for selected public transport vehicles. This includes at the time of game version 1.13.0-f8 (Sunset Harbor) the following vehicles: Bus, Trolley Bus, Tram, Metro, Monorail and Blimps. Advanced Vehicle Options will disable the spawn control for these vehicles, giving the priority to Cities:Skylines (or if activated to IPT and TLM)._

* **Vehicle Trailer compatibility references last updated**<br />
Vehicle asset creators have issues with creating trailers for articulated bus types. Cities Skylines does not yet support an additonal trailer attached to a bus. Therefore the asset creators have a workaround and a trailer for industry vehicles is attached. Doing this, the trailer will show up in a wrong category. Advanced Vehicle Options carries a reference list, which is used to re-categorize this wrong trailer type and list it properly under the correct category. This re-categorization is currently done for specified bus and trolley bus as well as some industrial trailers, which accidently have been tagged wrong by the author.<br /><br />The additional box will show the date and the version of Advanced Vehicle Option, when this reference list was revised.<br /><br />
**Reporting wrong vehicles and trailers**<br />
If a vehicle is not categorized properly, please use this [Issue Logger](https://github.com/CityGecko/CS-AdvancedVehicleOptions/issues/19) to report them.

### **Section "Support"**

This sections helps the user to understand the mod functionality and helps to find the log directory.

![Support](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_support.png)

* **Open the Advanced Vehicle Options Wiki**<br />
A click to this button will open the web browser and directs the user to the Wiki documentation covering the Advanced Vehicle Options mod functionality.

* **Open Cities:Skylines log folder (output_log.txt)**<br />
A click to this button will open the Windows Explorer and opens the directory, where the "output_log.txt". is located. Open the "output_log.txt" to review log messages, which could include error messages from the game and every installed asset.

***

### [Go back to the Home page](https://github.com/CityGecko/CS-AdvancedVehicleOptions/wiki)
