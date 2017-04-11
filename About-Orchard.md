# About Orchard
Orchard is a Luigi pipeline generation and management tool. It allows a user to create complex pipelines by using our configuration files. This helps keep teams from needing to learn how Luigi works because Orchard performs the complicated Luigi generation for them.


## Configuration Files
The user deals with two configuration files that we call the **link file** and the **configuration file**, respectively.
* The link file contains information about the pipeline that the user wants to run. This includes each of the modules, their input argument names, their output argument names, their dependencies, and any other information the user might require. This link file represents the structure of the pipeline and should only need to be created one time for each pipeline. If the pipeline changes then a new link file will need to be created.
* Using the link file, a configuration file can be generated using one of Orchards two applications, the Configuration File Generator. This application creates a valid configuration file that now requires the actual values for the arguments. The configuration file represents this run of the pipeline. It will likely need to be filled out every time you run the pipeline. It would be unnecessary to run the same pipeline with the same arguments. It has already been done!

Here are examples of these two files:

[Link File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/link.yaml)

[Configuration File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/config.yaml)


## Orchard Components
There are two applications in the Orchard software package. The first is called the **Configuration File Generator** and the other is the **Pipeline Driver**.


### Configuration File Generator
* There is only one main component to the [Configuration File Generator](https://github.com/acgt-tax-consultants/orchard/wiki/Config-File-Generator). It is the component that handles the generation of a valid configuration file from an input link file. A user who has correctly created a link file can use this tool to generate a configuration file. They will then fill out the values for their arguments in this file.


### Pipeline Driver
There are four main software components to Orchard: The Driver, the Configuration File Reader, the Branch Manager, and the Luigi File Generator.
* [The Driver](https://github.com/acgt-tax-consultants/orchard/wiki/Driver), as it sounds, is the component that is in control of Orchard. It is called by the user with a configuration and link file. It does basic validation on the input arguments, that they exist, making sure they are valid YAML file types, that they have the correct extension, etc. It also kicks off the other components and handles the passing of parameters between them. It calls the Configuration File Reader, the Branch Manager, and the Luigi File Generator in that order and then finally executes the generated Luigi file.
* [The Configuration File Reader](https://github.com/acgt-tax-consultants/orchard/wiki/Configuration-File-Reader) Reader has two main parts. 
  * It is the component that validates the users configuration file against the users link file. This step is checking to make sure they represent the same pipeline structure. If one of them has an extra module or more arguments than the other then this step will throw an error to the user specifying what went wrong.
  * It reads in the link file and configuration file and stores them in two easily accessible data structures. These data structures are returned to the Driver.
* [The Branch Mangager](https://github.com/acgt-tax-consultants/orchard/wiki/Branch-Manager) is the component that handles branching. Branching occurs when two or more pipelines share similarities in their link files. If two different pipelines run the exact same first module with the same input arguments then only one of them needs to run that module. The second run of the pipeline will intelligently use the outputs of that pipeline for the beginning of its own pipeline saving time at the computer cluster. This is called a branch. Orchard can recognize when a branch is necessary and find the 'best fit' link file that most closely matches its own from beginning to end. It will then create a directory inside of that pipelines directory where all of the new outputs will be placed. It does this by comparing the link and configuration files against every other run of the pipelines two configuration files. It outputs an updated configuration file data structure which has updated file paths for the inputs and outputs that point to the branching directory that was created.
* [The Luigi File Generator](https://github.com/acgt-tax-consultants/orchard/wiki/Luigi-File-Generator) is the component that handles the actual generation of a Luigi File. It uses the original link file data structure and the configuration file data structure created from the Branch Manager. This Luigi file is now ready to be kicked off by the driver to execute the pipeline.