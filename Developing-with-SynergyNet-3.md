SynergyNet 3 is a complete refactor of the previous versions of SynergyNet.  The project uses maven to organise the libraries used by its sub-projects.  This implementation utilises 3rd party libraries such as the google web toolkit and hazelcast to allow for improved networking features.

The artifactory that this project relies on is hosted on a private server, this means it may become unavailable in the future.  If this occurs, or you wish to use a simpler setup for development, try [SynergyNet 3.1](https://github.com/synergynet/synergynet3.1)

## Basic Project Setup

You'll need:

1. [Maven installed](http://maven.apache.org/)
2. An IDE with the ability to connect to this github repository, such as [Eclipse](http://www.eclipse.org/) (Eclipse IDE for java developers is recommended)
3. A maven plugin for your IDE, such as [the Sonatype maven plugin for Eclipse](http://eclipse.org/m2e/)
4. [OpenFire](http://www.igniterealtime.org/projects/openfire) (if you wish to use SynergyNet 3's networking features).
5. A GWT plugin for your IDE, such as [the GWT plugin for eclipse](https://developers.google.com/eclipse/docs/download) (if you wish to use SynergyNet 3's networking features).

Go to [http://tel.dur.ac.uk/artifactory/webapp/mavensettings.html](http://tel.dur.ac.uk/artifactory/webapp/mavensettings.html) and generate the `settings.xml` file which you'll need to put in `~/.m2/`

Import multiplicity3-parent into eclipse as a general (non-Java) project from this repository.  In eclipse go to file > import and select maven > Existing Maven Projects.  Ensure all the projects contained in multiplicity3-parent are selected and click finish.  

Then import the synergynet3-parent project from this repository also as a general (non-Java) project.  In eclipse go to file > import and select maven > Existing Maven Projects.  Ensure all the projects contained in synergynet3-parent are selected and click finish.  


## SynergyNet3 - Web Project Setup

After basic project setup, for each SynergyNet project with _web_ in its name ensure “Use Google Web Tool Kit” (Under Google > Web Toolkit)is ticked.  

Before running a web project click the GWT Compile Project button (this should be an icon in Eclipse showing a red box with G on it) and compile to ensure the project is up to date and compatible with separate browsers. 

You will need to install OpenFire and and set it up with several users and groups (see the [Example OpenFire Setup page](https://github.com/synergynet/synergynet3/wiki/Example-OpenFire-Setup-for-SynergyNet-3)).


## Running a SynergyNet3 project

Before running any applications for the first time run the `SNConfigurationApplication`.  This will allow you to set screen resolution and the parameters that any clients on the device use to connect to the synergynet networking cluster.

If you wish to run several instances of SynergyNet on the same device you can override the web settings established in the 'Config' app with one or more VM parameters. 

To change the host of the cluster use:
`-Dsynergynet3.host=`_`hostValue`_
(where _hostValue_ is the address of the cluster, this can be 'localhost' if running on the same machine.)

To change the port of the cluster use:
`-Dsynergynet3.port=`_`portValue`_ (where _portValue_ is the port to use, this is usually 5222.)

To change the hazelcast user use:
`-Dsynergynet3.user=`_`userValue`_ (where _userValue_ is a user name defined in OpenFire.)

To change the hazelcast password use:
`-Dsynergynet3.password=`_`passwordValue`_ (where _passwordValue_ is the password defined in OpenFire for the appropriate user.)

If running SynergyNet across several devices the cluster host value should be the address of the device that the !OpenFire service is running on.  For the teacher console (i.e. the web server) ensure the following is in the program arguments:
`-bindAddress` followed by the ip address of the machine.


## To Create a Jar Deployment

Ensure that any `src/main/resources` or `src/test/resources` folders on a project’s classpath do not have ** entries in their excluded fields.  Right click the project and select Export > Java > Runnable jar file.  