# 1.4.0 #
### Released ?? April, 2017 ###

* Add new module to manage generated Blender materials
* Add new modules for some existing import options
* Make Model Cleanup and uniform gaps options process individual models
* Better sort import options
* Improve logic to generate or reuse existing materials
* Change Model Cleanup import option to checkbox\*
* Stop storing LDraw colors and Blender materials together
* Remove old compatibility methods
* Rename some code to use `under_scores` formatting
* Reimplement direct color support to be more clear
* Various fixes and improvements

\* Due to this change, the plugin will fail to load upon first use. You will need to delete the `prefs/LDR-Importer.json` file, located at the same place as the plugin installation, to fix this. Apologies for this annoyance.