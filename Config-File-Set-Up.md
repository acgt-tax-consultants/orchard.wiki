## Configuration Files
The user deals with two configuration files that we call the **link file** and the **configuration file**, respectively. These files are in YAML format so you should be familiar with this before you begin. There are several YAML validation websites that you can use. Orchard does validation for you but you can also use an external resource to validate it more quickly. 

An example is: http://www.yamllint.com/ 

Below are descriptions of the two configuration files and then an example of each.
* The link file contains information about the pipeline that the user wants to run. This includes each of the modules, their input argument names, their output argument names, their dependencies, and any other information the user might require. This link file represents the structure of the pipeline and should only need to be created one time for each pipeline. If the pipeline changes then a new link file will need to be created.
* A configuration file can be generated with a link file using one of Orchards two tools, the Configuration File Generator. This application creates a valid configuration file that now requires the actual values for the arguments. The configuration file represents this run of the pipeline. It will likely need to be filled out every time you run the pipeline. It would be unnecessary to run the same pipeline with the same arguments. It has already been done!

Examples of these two files:

[Link File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/link.yaml)

[Configuration File](https://github.com/acgt-tax-consultants/orchard/blob/master/orchard/tests/data/config.yaml)

## Creating a Link File
All of the information described below is in the context of the example link file above. You can use that file as reference as you continue down through this guide.

To create a link file you must add a header to the file as follows. This contains housekeeping information that is helpful to the user to know version numbers of the pipeline represented by the link file.
```
config:
  pipeline_api_version: 1
  luigi_scheduler_ip: 127.0.0.1
  luigi_scheduler_port: 8082
```

Next comes the actual representation of the pipeline in the link file. This, again, is in YAML format, so you may want to familiarize yourself with it before continuing.

The first step is to include your modules names. They are contained within the 'modules' section. an example is:

```
modules:  
  - name: ModuleOne
```

The dash ('-') in front of name means that it is a list element in the yaml data type. In this case it means that the module will contain all of the information deeper in the data structure.

Dependencies between modules is represented by a 'dependencies:' section. Each module should be dependent on another, excluding a few modules, namely, the first in the pipeline. There may be several 'firsts' depending on your specific pipeline. Modules that don't have dependencies will simply not include the dependency section in their modules. The name of the dependency is the name of the module, not the executable path of the module. The dependency section can be added as follows:

```
dependencies:
    - ModuleOne
```

The name of the module is arbitrary because there is an element that contains the executable path of the module. You can add this path by using:

```
executable_path: module1
```

The next step is to add arguments. Arguments is its own subsection of the file with each argument in the section delineated by a 'name' like so:

```
arguments:
  - name: infile
  - name: outfile
    command: --out
    is_branch: false
    is_dyn_path: true
```

In the second argument, 'outfile' you can see some extra information. Sometimes arguments may include commandline flags, like in this example, '--out'.

Also, a change in the value of an argument, by default, would result in a branch in the pipeline. If a user does not want a variable to specifically result in a branch you can add the 'is_branch: false' command to represent this.

Lastly the 'outfile' that is generated for this particular module is intended to be a file that is used for this specific run of the pipeline (i.e., generated mid-run files, final output files, etc.) and as such is given the 'is_dyn_path: true' command. This notifies the branching system to redirect this output file to a specific branch structure folder instead of placing it into the main workspace folder, ensuring that this file from multiple runs of the pipeline will not conflict with one another.

Some arguments are exclusive in nature while others are optional. To represent these types of arguments in the link file a user should add either an 'exclusive:' section or 'optionals:' section accordingly. Exclusive means that out of the list of variables that are in the exclusive section, one, and only one should be filled out. Optional, on the other hand, indicates that none or any of the arguments can be filled. Examples of these two are shown here:

```
- exclusive:
    - name: required_exclusive_forward
      command: --required_exclusive_forward
      isFlag: true
```

```
- optionals:
  - name: optional_infile
    command: --optin
```

There are cases when a user might want to implement both of these options together, that a list of variables are both exclusive between each other but also optional. That is, the user does not need to provide an argument to this list, but if they do, one and only one variable should be filled. We handle this situation by nesting the exclusive variable section inside the optional variable section as shown here:

```
optionals:
  - exclusive:
    - name: optional_exclusive_forward
      command: --optional_exclusive_forward
      isFlag: true
    - name: optional_exclusive_reverse
      command: --optional_exclusive_reverse
      isFlag: true
```

