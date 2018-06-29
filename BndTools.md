# Tutorial 
- What is [Bnd](https://bnd.bndtools.org/)
- Before starting the tutorial you need to create a BndTools workspace
    - New -> Other -> Bndtools -> Bnd OSGi Workspace
    - Select the `bndtools/workspace` template
- [Turorial](http://bndtools.org/tutorial.html)

# Bundle Content
- open the .bnd file of a bundle
- add packages you want to export into the `Export Packages` section
- add all other packages you want to be contained into the `Private Packages` Section. Otherwise they will not be contained in the generated jar.

# Adding local jars
- Open Window -> Perspective -> Open Perspective -> Other -> BndTools

If the Repositories view will not open automatically:
- Open Window -> Show View -> Other -> Repositories
- Drag and Drop jars into Local folder.

# Resolve Bundles
- open .bndrun file
- switch to the Run tab
- add bundles you want to run in the OSGi Environment into the `Run Requirements`
- check `Auto-resolve on save`
- After save or clicking the `Resolve` button Bnd will try to resolve the bundels needed and add them into the `run Bundles` section. It will use the local jars.