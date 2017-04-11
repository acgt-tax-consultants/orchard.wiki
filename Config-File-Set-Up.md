## Configuration Files
The user deals with two configuration files that we call the **link file** and the **configuration file**, respectively.
* The link file contains information about the pipeline that the user wants to run. This includes each of the modules, their input argument names, their output argument names, their dependencies, and any other information the user might require. This link file represents the structure of the pipeline and should only need to be created one time for each pipeline. If the pipeline changes then a new link file will need to be created.
* Using the link file, a configuration file can be generated using one of Orchards two applications, the Configuration File Generator. This application creates a valid configuration file that now requires the actual values for the arguments. The configuration file represents this run of the pipeline. It will likely need to be filled out every time you run the pipeline. It would be unnecessary to run the same pipeline with the same arguments. It has already been done!

Here are examples of these two files:

[Link File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/link.yaml)

[Configuration File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/config.yaml)