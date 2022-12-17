# Installation and Download

QFLan does not require any installation process, apart for a working installation of **Java 11**, the latest LTS version, 
- The tool supports both Oracle JDK and OpenJDK. It has been tested on
  - Oracle JDK: 
     - Mac Os Big Sur, Mac Os Catalina (previous versions of the tool)
     - Windows 10 Pro
     - Install it using: [Download Java 11 here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
  - OpenJDK: Ubuntu 20.10
    - The correct version of Java can be installed on ubuntu running in a terminal:
      - `sudo apt install openjdk-11-jre-headless`



QFLAN is a multi-platform application. It does not require any installation process, apart from a working installation of <strong>Java 11</strong>:
- Install <strong>Java 11</strong> from https://www.oracle.com/java/technologies/javase-jdk11-downloads.html

Please, download and uncompress the correct version of QFLan:
- [QFLan for MAC OSX machines](https://alumnisssup-my.sharepoint.com/:u:/g/personal/andrea_vandin_santannapisa_it/Ea_udjRV9RpPjZBY6pTWxmwBRSZ6aFQ0Afs0SKPYV3bLBA?e=nFauFx)
- [QFLan for Windows machines](https://alumnisssup-my.sharepoint.com/:u:/g/personal/andrea_vandin_santannapisa_it/Ef_UNFVWnjZLkdqa4PKTxYQBNAMWlSWHS7UB5AtkTbGo0A?e=sUlfVx)
- [QFLan for Ubuntu machines](https://alumnisssup-my.sharepoint.com/:u:/g/personal/andrea_vandin_santannapisa_it/ESYXZdoEgjNJisrDsBj8RO0Bu5QjA0DSHM6Bf8cog0nRnQ?e=vRgqOX)

# First run


1. __Fully decompress__ the downloaded archive (e.g., Mac users should extract the QFLan app within the .dmg file in some appropriate folder)
1. __Run__ the executable contained in the extracted folder.
1. QFLan will suggest a default workspace (i.e., a folder where all the created files will be stored). We suggest to do not use the default suggested folder, but rather to select one which does not require any privileges to be accessed.

1. At first run users will be required to perform a simple extra installation step, as shown in the following screenshot:
 	- Download the required jar file by clicking on multivestaQFLan.jar ([the file can be found here](https://github.com/qflanTeam/QFLan/blob/master/ws418/it.imt.qflan.core/distr/multivestaQFLan.jar))
 	- Tell QFLan where to find the downloaded jar file by locating it via the "Browse" button


<img class="aligncenter" src="https://raw.githubusercontent.com/qflanTeam/QFLan/master/qflanLibrary.png" alt="QFLan library missing" />


# Troubleshooting

## In case of problems at startup due to missing/wrong JVM
If you have multiple versions of Java installed in your machine, you might experience startup problems. In this case, you should tell QFLan  which version to use.
These are two examples using Ubuntu or Mac OSx machines.
- NOTE: These are example paths, you might have a slightly different path in your machine

Open QFLan.ini and add:<br/>
__if using Ubuntu__<br/>
`  -vm`<br/>
`  /usr/lib/jvm/java-11-openjdk-amd64/bin/java`<br/>

__if using Mac OSx__<br/>
`  -vm`<br/>
`  /Library/Java/JavaVirtualMachines/jdk-11.0.14.jdk/Contents/Home/bin/java`<br/>

__if using Windows__, identify and use the path to the java 11 installation

1. This should be given in two lines, without preceding spaces. If you write '-vm path' in the same line, or if you have spaces before -vm, the option might be ignored
2. The above path is given for a given ubuntu installation. Check if it is correct for your machine.

## Mac OSX specific issues
Upon downloading QFLan you might get error
>__QFLan is damaged and can't be opened__

This is an issue of Mac OS. You can easily solve it by executing the following in a terminal:
`xattr -cr /Applications/QFLan.app`
- You might have to replace QFLan's full path if different
- This is explained in this [youtube video](https://www.youtube.com/watch?v=6fqzb4qpgcs).