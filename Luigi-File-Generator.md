## The Luigi File Generator
The Luigi File Generator is the component that handles the actual generation of a Luigi File. It uses the original link file data structure and the configuration file data structure created from the Branch Manager. This Luigi file is now ready to be kicked off by the driver to execute the pipeline.

### Component Specification
* Input Arguments:
   * Link File Data Structure
   * Updated Configuration File Data Structure
* Output:
   * Luigi File Path
* Generates
   * Luigi File