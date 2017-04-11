# The Pipeline Driver Tool
The Pipeline Driver Tool is the main tool of the Orchard software package. It is the one that actually generates a Luigi pipeline, as specified by the user in the configuration and link files, and then kicks off that pipeline.

There are four main software components to Orchard: 
* The [Driver](https://github.com/acgt-tax-consultants/orchard/wiki/Driver)
* The [Configuration File Reader](https://github.com/acgt-tax-consultants/orchard/wiki/Configuration-File-Reader)
* The [Branch Mangager](https://github.com/acgt-tax-consultants/orchard/wiki/Branch-Manager)
* The [Luigi File Generator](https://github.com/acgt-tax-consultants/orchard/wiki/Luigi-File-Generator)