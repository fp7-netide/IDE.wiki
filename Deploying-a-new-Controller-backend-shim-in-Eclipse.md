First of all we are going to show the related projects that we have in Eclipse for this goal:

    eu.netide.configuration
    eu.netide.configuration.launcher  
    eu.netide.configuration.generator

For each controller framework that you want to deploy, an installation script needs to be developed. You have to place it into eu.netide.configuration.launcher, more specifically, in the corresponding script file, which will be named similarly to /scripts/install_controllerX.sh As an example, you can see the installation script of Floodlight framework below:

    #!/bin/bash
    cd
    if [ ! -d ~/Engine ]; then

        sudo apt-get --yes install ant openjdk-7-jdk openjdk-7-doc openjdk-7-jre-lib
        git clone https://github.com/floodlight/floodlight.git -b v0.90
        git clone -b development https://github.com/fp7-netide/Engine
        cp -r Engine/fl-odl/src/main/java/net/floodlightcontroller/interceptor/     floodlight/src/main/java/net/floodlightcontroller/
        cp -r Engine/utils/ide/floodlightdefault.properties floodlight/src/main/resources
        cp -r Engine/utils/ide/net.floodlightcontroller.core.module.IFloodlightModule floodlight/src/main/resources/META-INF/services
        cp -r Engine/utils/ide/build.xml floodlight
        cp -r Engine/utils/ide/json-20140107.jar floodlight/lib
   
        cd floodlight/
        ant
   
    elif [ ! -d ~/floodlight ]; then

        sudo apt-get --yes install ant openjdk-7-jdk openjdk-7-doc openjdk-7-jre-lib
        git clone https://github.com/floodlight/floodlight.git -b v0.90

        cp -r Engine/fl-odl/src/main/java/net/floodlightcontroller/interceptor/ floodlight/src/main/java/net/floodlightcontroller/
        cp -r Engine/utils/ide/floodlightdefault.properties floodlight/src/main/resources
        cp -r Engine/utils/ide/net.floodlightcontroller.core.module.IFloodlightModule floodlight/src/main/resources/META-INF/services
        cp -r Engine/utils/ide/build.xml floodlight
        cp -r Engine/utils/ide/json-20140107.jar floodlight/lib
  
        cd floodlight/
        ant
    else
        echo "Floodlight seems to be already installed. Skipping..."
  
    fi

After having developed the script, you have to indicate to Vagrant that it needs to catch this new script to set up the controller. This action is indicated in the eu.netide.configuration.generator/src/ eu.netide.configuration.generator.vagrantfile/VagrantGenerator.xtend file. You can see below as this is indicated for the Floodlight script:

    def compile(Resource input, IResource res) {
	url = bundle.getEntry("scripts/install_floodlight.sh")
	var floodlightscriptpath = scriptpath(url)

    […]

    «IF requiredPlatforms.contains("Floodlight")»
	config.vm.provision "shell", path: "«floodlightscriptpath»", privileged: false
    «ENDIF»

Finally, in order to use the controller in our topologies we have to pay attention to the next file:
eu.netide.configuration.launcher /src/eu.netide.configuration.launcher/ControllerDeploymentDelegate.xtend.

In this file we have to add the different configurations that we want to use with this new controller framework. As always, the different configurations are the possible combinations between  backends and shims. You can see an example below of a possible combination between Floodligth backend and Ryu shim.

    for (c : ne.controllers) {
	var controllerplatform = configuration.attributes.get("controller_platform_" + c.name) as String

	if (controllerplatform == NetIDE.CONTROLLER_ENGINE) {
		var serverplatform = configuration.attributes.get("controller_platform_target_" + c.name) as String
		var clientplatform = configuration.attributes.get("controller_platform_source_" + c.name) as String
                   if (serverplatform == NetIDE.CONTROLLER_RYU && clientplatform == NetIDE.CONTROLLER_FLOODLIGHT) {
			var clientcontrollerpath = (configuration.attributes.get(
				"controller_data_" + c.name + "_" + controllerplatform) as String).absolutePath


			cmdline = getCommandLine("Floodlight_backend", clientcontrollerpath, c)
					
			var clientthread = new Thread() {
				var File workingDir
				var ArrayList<String> cmdline

				def setParameters(File wd, ArrayList<String> cl) {
					this.workingDir = wd
					this.cmdline = cl
				}

				override run() {
					super.run()
					startProcess(cmdline, workingDir, location, monitor, launch, configuration, env)
				}
			}
					
			clientthread.setParameters(workingDir, cmdline)
			clientthread.start

			cmdline = getCommandLine("Ryu_Shim", clientcontrollerpath, c)

			var serverthread = new Thread() {
				var File workingDir
				var ArrayList<String> cmdline

				def setParameters(File wd, ArrayList<String> cl) {
					this.workingDir = wd
					this.cmdline = cl
				}

				override run() {
					super.run()
					startProcess(cmdline, workingDir, location, monitor, launch, configuration, env)
				}
			}
					
			Thread.sleep(2000)
					
			serverthread.setParameters(workingDir, cmdline)
			serverthread.start
					
					

	}
