## Getting Started
This guide describes the required steps to set up the development environment for IQM using Eclipse, Git, and Maven.

## System Requirements
Oracle JDK 9 or higher ([https://openjdk.java.net](https://openjdk.java.net) or [https://www.oracle.com/technetwork/java/javase/downloads/index.html](https://www.oracle.com/technetwork/java/javase/downloads/index.html))
Eclipse SDK ([https://www.oracle.com/technetwork/java/javase/downloads/index.html](https://www.oracle.com/technetwork/java/javase/downloads/index.html)), or any other Java SDK. However, for this guide we will use Eclipse.
Apache Maven 3.x ([https://www.oracle.com/technetwork/java/javase/downloads/index.html](https://www.oracle.com/technetwork/java/javase/downloads/index.html))
(Optional) TortoiseGit or any other Git desktop integration software with a convenient GUI for handling svn commands ([http://tortoisegit.tigris.org](http://tortoisegit.tigris.org))

## Installation
Oracle JDK
Download and install the Oracle JDK 9 or higher for your operating system (OS) from here. 
Ensure, that the Oracle JVM is installed correctly and set as your default JVM by typing:
$ java -version

The output should yield something like:
openjdk version "12.0.2"
OpenJDK Runtime Environment (build 12.0.2+10)
OpenJDK 64-Bit Server VM (build 12.0.2+10, mixed mode, sharing)

According to the installation instructions and depending on your OS you will have to set environment variables for Path and JAVA_HOME; simply follow the guides and install everything in the default paths.

## Eclipse SDK
Download the Eclipse SDK from and unzip it to a custom location.
Install some useful Eclipse plugins for the development as you like:
- WindowBuilder ([http://www.eclipse.org/windowbuilder/](http://www.eclipse.org/windowbuilder/), Eclipse update site: http://download.eclipse.org/windowbuilder/WB/release/R201209281200/4.2/)
- MoreUnit ([http://moreunit.sourceforge.net](http://moreunit.sourceforge.net)/, Eclipse update site: [http://moreunit.sourceforge.net/update-site/](http://moreunit.sourceforge.net/update-site/))
Of course you are free to install any other Eclipse version or IDE using the package manager on your Linux system, but keep in mind the compatibility of your plugins.

Workspace selection
Run Eclipse, select a workspace for the development and hit OK. 
Note: Subsitute <yourUser> with your user name or choose a different custom location.

On other systems than Linux, you might have to change the default workspace encoding to UTF-8.
Use Window -> Preferences from the Eclipse menu and search for "encoding".
Workspace encoding
This is important, since internationalization may be stored in UTF-8 encoded text files.

Set the default JVM to JDK on your system.
Default JVM

## Apache Maven
Download Apache Maven from and install it according to the installation instructions for your OS.
We recommend to use the precompiled binaries for your platform.

When your installation is successful, run 
mvn --version 
from your command line, which should produce something like the following, depending on your OS:
Apache Maven 3.5.4 (1edded0938998edf8bf061f1ceb3cfdeccf443fe; 2018-06-17T20:33:14+02:00)
Maven home: D:\Eclipse\apache-maven-3.5.4\bin\..
Java version: 12.0.2, vendor: Oracle Corporation, runtime: D:\OpenJDK\jdk-12.0.2
Default locale: de_AT, platform encoding: Cp1252
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"

## Setup
### Source Checkout from GitHub
Prepare local working copy
In order to check out the source from the IQM repository, you have to create a directory at a file system location where the source files will be stored.
You have to have write permissions on that directory. For this guide, we will use the %IQMROOT% variable referring to this directory.
For convenience, we will create an iqm-source folder in the user's home directory for this purpose, so that %IQMROOT% points to 
- /home/<yourName>/iqm-source (Linux), 
- /Users/<yourName>/iqm-source (Mac OS X), or 
- C:\Users\<yourName>\iqm-source (Windows), respectively.

Check out the head revision of IQM to %IQMROOT%.

### Import the custom libraries
Use the pre-configured script import_custom_libs.* from the %IQMROOT%/application directory in order to import all required libraries not available in central maven repositories.
On Windows systems simply execute the batch file import_custom_libs.bat, on Unix based systems execute the bash script from the shell using ./import_custom_libs.sh.
Maven will download any required libraries and create a repository at the user's home directory using .m2 as the base for the maven repository.

### Build the Eclipse project files
The project is pre-configured for an automated creation of eclipse projects for the IQM modules.
The superior (top-level) pom.xml is located in %IQMROOT%/application/.
Open a new command prompt at the pom's location and type 
mvn clean eclipse:clean eclipse:eclipse 
in order to create entirely new projects. 
The output should be something like the following:
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO]
[INFO] IQM ............................................... SUCCESS [7.034s]
[INFO] IQM - API ......................................... SUCCESS [6.592s]
[INFO] IQM - Standard Image Operator Bundle .............. SUCCESS [2.725s]
[INFO] IQM - Standard Plot Operator Bundle ............... SUCCESS [0.218s]
[INFO] IQM - Application Core ............................ SUCCESS [0.308s]
[INFO] IQM - Application ................................. SUCCESS [0.788s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 23.184s
[INFO] Finished at: Wed May 15 18:30:49 CEST 2013
[INFO] Final Memory: 7M/17M
[INFO] ------------------------------------------------------------------------

### Import the Eclipse projects into Eclipse
Run Eclipse and select File -> Import..., select General -> Existing Projects into Workspace and hit "Next":
Import existing projects into the Eclipse workspace, step 1

Select the root directory by browsing to %IQMROOT%:
Import existing projects into the Eclipse workspace, step 2

Keep all projects selected and hit FINISH.

You will get some errors in the first place, but these are quickly resolved by adding the variable M2_REPO as classpath variable in Eclipse.
M2_REPO is missing, step 3

Select Window -> Preferences and search for "Classpath Variables" and hit the New... button.
Import existing projects into the Eclipse workspace, step 4

Add the path to your local maven repository, which is located at your user directory at .m2/repository.
Add the path to the local maven repository, step 5

Perform a first test run
Create a new run configuration: 
- Use a custom name for the configuration
- Run the iqm-app project
- Use at.mug.iqm.main.IQM as the main class
Eclipse run configuration

Hit "Run" and the application will start within your Eclipse IDE.

