# Installation/Start
- [Download](http://felix.apache.org/downloads.cgi)
- unzip it into `/felix-framework`
- open (Power)shell and navigate to `/felix-framework`
- start felix: `java -jar .\bin\felix.jar`
- start felix and import jars from a folder: `java -jar .\bin\felix.jar -b C:\Path\jars`

# Commands
- `lb`: list all installed bundles
- `install file:/C:/Path/foo.jar`: install foo.jar
- `start file:/C:/Path/foo.jar`: install and start foo.jar
- `uninstall X`: uninstalls bundle X
- `system:exit 0`: quit