## ...using the Eclipse Marketplace
1. Open your Eclipse installation and navigate to ```Help->Eclipse Marketplace...``` in the Menubar. 
2. Search for ```NetIDE```, click ```Install``` and follow the instructions. After restarting Eclipse, NetIDE is ready to run.

## ...using the Update Site
1. Open your Eclipse installation and navigate to ```Help->Install New Software...```. 
2. Enter ```http://updatesite.netide.eu/stable``` for a stable installation or ```http://updatesite.netide.eu/nightly``` for nightly builds.
3. Select ```NetIDE``` click ```Next``` and follow the instructions. After restarting Eclipse, NetIDE is ready to run.


## ...by building from source

Check out the ```maven``` branch, navigate to the folder ```releng/eu.netide.parent``` and type ```mvn package```. The build process can take some time.

Once it has finished, you'll find the contents of an eclipse update site as a zip file in ```releng/eu.netide.product/target```.

Open your Eclipse Luna installation, go to ```Help->Install New Software->Add->Archive``` and specify the location of the zip file.

Select NetIDE from the list and follow the instructions. After restarting Eclipse, NetIDE is ready to run.