# Usage of debugger tool in NetIDE eclipse
The debugger tool runs automatically in Eclipse with Ryu_shim and POX_shim for now. The first thing that you have to do before running the NetIDE environment, is to create a folder called results into your project, as you can see in the next picture.

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/results_folder.png)

Once your execution has finished, you can find two files in the results folder (if you cannot see these files automatically, right click on the results folder and select refresh). Two types of file have been created, on one hand a text file with the results of the execution logs and on the other hand a pcap file, with the Network packages exchanged between the shim and the backend.
To be able to see the pcap file in Eclipse, it is necessary to install Wireshark in Eclipse.

## Install Wireshark in Eclipse

### Installing Linux Tools Project Content

The easiest way to install plug-ins and other software provided by the Linux Tools Project is to directly download and install plug-ins from the Linux Tools Update Site. This can be done through the Install New Software dialog. To do so, follow these steps:

1. Go to Help > Install New Software... to open the Install dialog. 

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/install_by_help.png)

2. Click the Add... button; this will display the Add Site dialog. 

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/add.png)

3. Enter http://download.eclipse.org/linuxtools/update in the Location: field and "Linux Tools" in the Name: field and click OK. This will add the Linux Tools Project update site to the list of available sites.

4. To install all check the corresponding box and click the Next button, following the wizard.

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/linux_tools.png)

5. Check if LTTng library has been installed and install them if it is necessary, as you can see in the following picture:

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/LTTng.png)

6. Install Pcap library, this installation is necessary to be able to choose the Network Tracing perspective, which is the perspective to analyse the Pcap files.

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/pcap_library.png)

Once you have installed the necessary libraries, your environment is ready to show pcap files, in order to do this you have to open the Network Tracing perspective and create a new Tracing project.

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/tracing_project.png)

Now, you just have to copy the pcap file from the results folder to the folder in Tracing project and you can analyse the pcap file in detail. An example of a pcap file in Eclipse is showed in the next picture.

![](https://github.com/fp7-netide/IDE/blob/development/screenshots/pcap_file.png)