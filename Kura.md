# Emulator
## Install
- [Download](https://www.eclipse.org/kura/downloads.php) User Workspace. 
    - *Note: Version 3.1.1*
- Copy `org.eclipse.kura.emulator` into your workspace root (you can add it into .gitignore)
- Copy `target-definition` into your workspace root (you can add it into .gitignore)
- Import Emulator into Eclipse
- Import `target-definition` into Eclipse
- open `target-definition` -> `kura-equinox_X.target` 
- click `Set Target Platform` in the top left corner (If the file contains errors you need to change the Locations in the Locations section)
    - if the projects still contain errors try to rebuild the projects using their `.bnd` file
- Use the OSGi Launch configuration: `Kura_Emulator_Linux.launch`
    - If you want to run the emulator with the subscriber bundles see [[1]](http://se-sequoia07.fzi.de:3000/BWCPS/BWCPS-Example/wiki/Kura#import-to-target-definition-if-emulator-is-used) before starting the emulator

## Start and Kura Configuration
- Run the `Kura_Emulator_Linux.launch` configuration
- Open a web browser and go to `localhost:8080`
- User: admin, Password: admin
- Open Cloud Services -> MqttDataTransport
- Edit the broker-url: e.g.: `tcp://iot.eclipse.org:1883/`
- Click on Apply
- Click on Connect


<a href="img/kura_cloudservice_config.png"><img src="img/kura_cloudservice_config.png" width="460" alt="Configuration of Cloud Service"></a> 
- The subscriber will now listen to if something is published

## Import Bundles To Kura
### Import to target-definition (If Emulator is used)
- open target-definition project and `kura-equinox_X.target`
- click `Add... -> Directory` and select the folder containing the extracted jars
- click `Reload Target Platform` in the top right corner
- modify `launch configuration`
 
<a href="img/launch_config.png"><img src="img/launch_config.png" width="460" alt="Launch Configuration"></a> 

- uncheck `org.eclipse.equinox.ds`
- check all `de.fzi.bwcps.example.*` bundles
- check `org.apache.felix.framework`
- check `org.apache.felix.scr`
- run the emulator