# Contributing

Follow the steps in the Readme file to check out the plugin code.

If you like to contribute to the project, please notice the following:
* We have four maintained branches:
 * ```master```: Contains the latest stable version and is only updated on a new release
 * ```development```: The latest and greatest. New features are merged in here.
 * ```maven```: Regularly pulls from the development branch. Maven metadata for plugins which contribute to the nightly builds is added here.
* ```EclipseUpdateSite```: Reflects the version of NetIDE which is currently available on the Eclipse Marketplace.

* Please use Feature branches. Create a new branch for each feature and each bug fix and, when deemed mature, create a pull request to the development branch.

* It is generally recommended to regularly merge the ```development``` branch into your feature branches. This can prevent a lot of conflicts and thus frustration once you decide to merge your feature branch into ```development```.

* ```.project``` and ```.classpath``` files as well as ```.settings``` folders have to be uploaded as well since they provide vital information for importing and building plugins.