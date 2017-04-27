## Configuration Files
The user deals with two configuration files that we call the **link file** and the **configuration file**, respectively. These files are in YAML format so you should be familiar with this before you begin. There are several YAML validation websites that you can use. Orchard does validation for you but you can also use an external resource to validate it more quickly. 

An example is: http://www.yamllint.com/ 

Below are descriptions of the two configuration files and then an example of each.
* The link file contains information about the pipeline that the user wants to run. This includes each of the modules, their input argument names, their output argument names, their dependencies, and any other information the user might require. This link file represents the structure of the pipeline and should only need to be created one time for each pipeline. If the pipeline changes then a new link file will need to be created.
* A configuration file can be generated with a link file using one of Orchards two tools, the Configuration File Generator. This application creates a valid configuration file that now requires the actual values for the arguments. The configuration file represents this run of the pipeline. It will likely need to be filled out every time you run the pipeline. It would be unnecessary to run the same pipeline with the same arguments. It has already been done!

Examples of these two files:

[Link File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/link.yaml)

[Configuration File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/config.yaml)