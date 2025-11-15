This page will cover the different binaries that are available for download and usage.
# The Base Binary
This is the file `StarSpawners-{VERSION}.jar` where `{VERSION}` is the version that can be found as GitHub Tags. 
This contains the base code of StarSpawners itself and the main logic. This is the binary published to the Maven Repository and the one that should be used to depend on in development.
# The Plugin Binary (Name TBD)
This is the file `StarSpawners-{VERSION}-plugin.jar` where `{VERSION}` is the version that can be found as GitHub Tags.  
This contains everything in the base binary, required dependencies not included in StarMCLib and Spigot/Paper specific plugin loading. This binary should be used with the StarMCLib plugin. It does not contain any conflicts with what is included in StarMCLib and what StarSpawners needs 
# The Standalone Binary 
This is the file `StarSpawners-{VERSION}-standalone.jar` where `{VERSION}` is the version that can be found as GitHub Tags.  
This contains everything in the base library, and all required dependencies, including those found in StarMCLib.  
This binary SHOULD NOT be used with StarMCLib installed as there could be major conflicts due to how Java Class Loading and Linking works and will have unintended and ambiguous side effects. A warning will appear in console if StarMCLib is detected