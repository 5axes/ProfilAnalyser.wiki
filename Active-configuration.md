Function to analyse the active configuration in Cura.

In this help we will develop an example of analysis of the current profile with a particular analysis on the parameter [Wall Distribution Count](https://github.com/Ghostkeeper/SettingsGuide/blob/master/resources/articles/shell/wall_distribution_count.md).

After exporting the current configuration via the "**View Active Configuration**" function of the plugin. We will filter the parameters in the active configuration on the parameter **Wall Distribution Count**.

![Filter on the parameter Wall Distribution](https://github.com/5axes/ProfilAnalyser/blob/main/Images_doc/filter.png)

The page shows that in our example the active parameter at the top level (the extruder level) comes from a default setting made at the initial parameter at the machine level (here Creality Ender-3) 

![Active configuration](https://github.com/5axes/ProfilAnalyser/blob/main/Images_doc/active-configuration.png)

If the user changes the parameter in Cura :

![User modification](https://github.com/5axes/ProfilAnalyser/blob/main/Images_doc/user_modi.png)

The new export will show that the value used for printing is impacted by the user's setting (made at the extruder level.)

![Active configuration user modification](https://github.com/5axes/ProfilAnalyser/blob/main/Images_doc/active-configuration-user-modification.png)