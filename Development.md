# Installation 
- install [Eclipse Modelling Tools](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/oxygen3a)
- install Plugin [SensIDL](https://github.com/SENSIDL-PROJECT/SensIDL/wiki/Download)
- install Plugin [BndTools](http://bndtools.org/installation.html)
- import [BWCPS-project](http://se-sequoia07.fzi.de:3000/BWCPS/BWCPS-Example) via Git into Eclipse
- install Kura or use the [emulator](http://se-sequoia07.fzi.de:3000/BWCPS/BWCPS-Example/wiki/Kura#emulator)

# Run
If the installation is finished the publisher and subscriber can be started.
## Publisher
- open `de.fzi.bwcps.example.publisher`
- open `run.bndrun`
- click `Run OSGi` in the top right corner
- now the published messages should appear in the console

You can **export** the bundles as jars and run them on another Apache Felix Environment (e.g. on a board). After exporting (see below) you need to open the jar an extract the jar folder. The jars in the jar folder can be installed in another OSGi environment. Check [here](http://se-sequoia07.fzi.de:3000/BWCPS/BWCPS-Example/wiki/Apache-Felix) to see how to install and import the bundles into Apache Felix.
- open `de.fzi.bwcps.example.publisher`
- open `run.bndrun`
- click `Export` in the top right corner

## Subscriber
- open `de.fzi.bwcps.example.subscriber`
- open `run.bndrun`
- click `Export` in the top right corner
- select `Executable JAR`
- Select where to export the jar
- Open the jar and extract the jar folder
- [import bundles into kura](http://se-sequoia07.fzi.de:3000/BWCPS/BWCPS-Example/wiki/Kura#import-bundles-to-kura) 
- start Emulator
*note: When the emulator is started and the subscriber will not receive any messages [check if Kura is set correctly in the web interface](http://se-sequoia07.fzi.de:3000/BWCPS/BWCPS-Example/wiki/Kura#start-and-kura-configuration)*
