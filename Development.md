# Installation 
- install [Eclipse Modelling Tools](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/oxygen3a)
- install Plugin [SensIDL](https://github.com/SENSIDL-PROJECT/SensIDL/wiki/Download)
- install Plugin [BndTools](http://bndtools.org/installation.html)
- import [BWCPS-project](http://se-sequoia07.fzi.de:3000/BWCPS/BWCPS-Example)
- !!! Emulator + target definintion

# Run
## Publisher
- open `de.fzi.bwcps.example.publisher`
- open `run.bndrun`
- click `Run OSGi` in the top right corner
- now the published messages should appear in the console
## Subscriber
- open `de.fzi.bwcps.example.subscriber`
- open `run.bndrun`
- click `Export` in the top right corner
- select `Executable JAR`
- Select where to export the jar
- Open the jar and extract the jar folder
### Import to target-definition
- open target-definition project and `kura-equinox_X.target`
- click `Add... -> Directory` and select the folder containing the extracted jars
- click `Reload Target Platform` in the top right corner

### Start Emulator
- run the emulator

# Export
You can export the bundles as jars and run them on another Apache Felix Environment (e.g. on a board). After exporting (see below) you need to open the jar an extract the jar folder. The jars in the jar folder can be installed in another OSGi environment. 

## Publisher
- open `de.fzi.bwcps.example.publisher`
- open `run.bndrun`
- click `Export` in the top right corner

## Subscriber