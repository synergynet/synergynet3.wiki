These instructions relate to the SynergyNet projects which utilise the Kinect for tracking.  Before setting up these projects you must have SynergyNet 3 setup for either [running from the compiled binaries](https://github.com/synergynet/synergynet3/wiki/Running-SynergyNet-3) or [development](https://github.com/synergynet/synergynet3/wiki/Developing-with-SynergyNet-3).  

To enable this project to compile and run correctly you must have OpenNI, the SensorKinect Driver and NITE installed.  To install these packages and setup the Kinect to use them follow these instructions:

----
Before running either the [compiled version](http://code.google.com/p/hands-to-tuio-java/downloads/detail?name=HandsTUIO.zip) in the downloads or the development build you must have OpenNI, the SensorKinect Driver and NITE installed.

# Setting up OpenNI, Primesense & NITE #

The following instructions are based on those given in [Andrew Davison's HandTracker project](http://fivedots.coe.psu.ac.th/~ad/jg/nui165/index.html).

To install these packages and setup the Kinect to use them follow these instructions:


---

_For Windows:_ (Instructions derived from [Andrew Davison's HandTracker project](http://fivedots.coe.psu.ac.th/~ad/jg/nui165/index.html))

  1. OpenNI
    * Download [OpenNI (v1.5.2.23)](http://reconstructme.net/?wpdmdl=26)
      * In "OpenNI Binaries" select the stable branch and download
    * Install the package from the downloaded executable
  1. SensorKinect Driver
    * Download the relevant [SensorKinect Driver (v5.1.0.25)](https://github.com/avin2/SensorKinect/)
      * Select the stable branch and download
    * Install the SensorKinect Driver
      * Unzip the download and install from the appropriate executable
  1. NITE
    * Download [NITE (v1.5.2.21)](http://ftp.aip.org/epaps//am_j_phys/E-AJPIAS-81-015210/nite-win32-1.5.2.21-redist.msi)
      * In "OpenNI Compliant Middleware Binaries" select either the stable branch and download
    * Install the package from the downloaded executable
  1. Plug in the Kinect
    * Ensure the Kinect is powered from the mains and plug it into the PC
    * Allow windows to load the SensorKinect motor, camera and audio drivers.

---

_For OSX:_ (Instructions derived from [The Simple-OpenNI project](http://code.google.com/p/simple-openni/wiki/Installation))

  1. Ensure [Xcode](http://developer.apple.com/technologies/tools/xcode.html) and [MacPorts](http://distfiles.macports.org/MacPorts/MacPorts-1.9.2-10.6-SnowLeopard.dmg) are installed.
  1. Download the [OpenNI OSX installer](http://code.google.com/p/simple-openni/downloads/detail?name=OpenNI_NITE_Installer-OSX-0.24.zip).
  1. Enter these commands into a terminal:
```
sudo port install git-core 
sudo port install libtool
sudo port install libusb-devel +universal
```
  1. Enter these commands into a terminal:
```
mkdir ~/Development/Kinect
cd Kinect
tar xvf OpenNI-Bin-MacOSX-v*.tar.bz2
sudo ./install.sh
```
  1. Enter these commands into a terminal:
```
mkdir ~/Development/Kinect
cd ~/Development/Kinect
mkdir OpenNI
mkdir Nite
cd OpenNI
```
  1. Enter these commands into a terminal:
```
tar xvf OpenNI-Bin-MacOSX-v*.tar.bz2
sudo ./install.sh
```

---

_For Linux:_ (Instructions derived from [The Simple-OpenNI project](http://code.google.com/p/simple-openni/wiki/Installation))

  1. Download the relevant [OpenNI Linux installer](http://www.openni.org/downloadfiles/opennimodules/).
  1. Extract all files to a directory named openNI.
  1. Enter these commands into a terminal:
```
cd ./openNI/OpenNI-Bin-Linux64-v*
sudo ./install
```
  1. Enter these commands into a terminal (if installer asks you for the key it is: `0KOIk2JeIBYClPWVnMoRKn5cdY4=`):
```
cd ./openNI/Nite-*
sudo ./install
```
  1. Download the relevant [SensorKinect Linux installer](http://www.openni.org/downloadfiles/opennimodules/).
  1. Extract `./openNI/avin2-SensorKinect-28738dc/SensorKinect-Bin-Linux*-v*.tar.bz2`
  1. Enter these commands into a terminal:
```
cd ./openNI/SensorKinect-Bin-Linux*-v*
sudo install
```

---


# For multiple hand tracking: #

The application can use two hands but with NITE multiple hands is often not activated by default.  To enable multiple hand you need to find the NITE.ini file.  Under windows file can be found at C:\Program File…\Prime Sense\NITE\Hands`*`\Data\Nite.ini (there may be multiple Hands`*` sub-folders, you will have to make the same changes in each.  Once found you need to uncomment (i.e. remove the leading semi-colons) the following the two lines from NITE.ini:
```
    ;AllowMultipleHands=1
    ;TrackAdditionalHands=1
```

----

	    
After installing the dependencies it is necessary to create entries for the Multiplexer and Kinect nodes on the hazelcast cluster.  OpenFire create a new group called Trackers and create users with the naming convention of tracker1, tracker2, tracker3...etc.

Ensure that any Kinect trackers have the identity of one of its users.

Also in OpenFire create a new group called multiplexers.  This should consist of one user: multiplexer.
Ensure that the multiplexer is class is run with this ID when using Kinect tracking.

Share these groups with all the other groups and ensure that any kinect trackers have the identity of one of its users.

Note that the [example embedded-db](https://github.com/synergynet/synergynet3/releases) archive already contains these entries.