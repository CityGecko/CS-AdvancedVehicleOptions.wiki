Advanved Vehicle Options is a mod for Cities Skylines that allows the user to customize various options for all vehicles used inside the game. The mod allows changes to build-in vehicles (standard assets) and workshop vehicles.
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

### Advanced Vehicle Options - Mod Option settings

This is the Mod Option Panel. It can be accessed from the Game main menu, click to Content Manager and then choosing "Mods" in the left section. Pick Advanced Vehicle Options to display the options.

![Option Panel](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options.png)

* **Section "General Settings"**

  This sections controls settings, which do not have an impact to the gameplay. The section also shows the release number.

    ![General Settings](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_general_settings.png)

    * Disable debug messages logging: if selected, the mod mill not log any of its activity to the output_log.txt. This file is the Cities Skylines game log located under <steampath>\steamapps\common\Cities_Skylines\Cities_Data and can help to detect potential conflicts / problems. If everything is working fine, activate this setting. Default setting is "deactivated".

     * Hide the User interface: if selected, the mod will hide the toolbar menu button and release space to other mods, which may need the space in the toolbar. If you do not want to change any vehicle properties anymore, active this setting. Default setting is "deactivated".

     * Disable warning for no available services at map loading: If selected, the mod will no longer raise a warning, if the user have a category, where no vehicle is active. For example, if you deactive vehicle spawning for all police cars, the game will no longer spawn any police car. This will have a heavy impact on your city, therefore the game will warn the user, that no service vehicle will be active for this category. Default setting is "deactivated".

* **Section "Game Balancing"**

    ![Game Balancing Options](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_game_balancing.png)
 
    * Enable capacity values for non-cargo and non-passenger vehicles: Certain vehicles have instead a cargo load or passenger capacity value a specific value for the intended task:

        - Fire Engines have a Firefighting Rate capacity; with a higher rate, fires will be extinguished faster (and vice versa)
        - Police Cars have a Crime Rate capacity; with a higher rate, the crime in the neighborhood will be decreased (and vice versa)
         - Maintenance Vehicles have a Maintainence Rate capacity; with a higher rate, the maintainence is more efficent

    All settings have an impact on the game balance, it is not recommended to edit / change these values. Default setting is "deactivated".

* **Section "Compatibility"**

  This sections controls the behaviour of Advanced Vehicle Options, when it detects, that there are other mods installed, which interfere with the changing settings. In this case, the priority for changing settings will be given to the additional mod and the internal capability is disabled.

  Each setting will inform you, if a certain mod is installed and activated in the Content Manager.

    ![Compatibility Options](https://github.com/CityGecko/CS-AdvancedVehicleOptions/blob/master/AdvancedVehicleOptions/Wiki/avo_options_compatbility.png)

    * [_Vehicle Color Expander_](https://steamcommunity.com/sharedfiles/filedetails/?id=1818462177): 
      if this mod is installed, it will take over the vehicle color settings from Advanced Vehicle Options. Colors for vehicles can not longer be defined by AVO. Setting is permanent and cannot be disabled by the user. Deactivate or uninstall _Vehicle Color Expander_ in the Content Manager to regain control. 

    * [_Transport Lines Manager_](https://steamcommunity.com/sharedfiles/filedetails/?id=1312767991): 
      if this mod is installed, it will take over the the capacity and the spawn control settings from Advanced Vehicle Options. These vehicle settings can not longer be defined by AVO. Setting is permanent and cannot be disabled by the user. Deactivate or uninstall the _Transport Lines Manager_ in the Content Manager to regain control. 

    * [_Improved Public Transport_](https://steamcommunity.com/sharedfiles/filedetails/?id=928128676):
      if this mod is installed, it will take over the the capacity, the maximum speed and the spawn control settings from Advanced Vehicle Options. These vehicle settings can not longer be defined by AVO. Deactivate or uninstall _Improved Public Transport_ in the Content Manager to regain control. 

Advanced Vehicle Options - Mod Overview
Advanced Vehicle Options - Vehicle Categories
Advanced Vehicle Options - Search
Advanced Vehicle Options - Parameters
