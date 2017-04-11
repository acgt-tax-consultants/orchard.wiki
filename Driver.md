## The Driver
As it sounds, this is the component that is in control of The Pipeline Driver Tool. It is called by the user with a configuration and link file. It does basic validation on the input arguments, that they exist, making sure they are valid YAML file types, that they have the correct extension, etc. It also kicks off the other components and handles the passing of parameters between them. It calls the Configuration File Reader, the Branch Manager, and the Luigi File Generator in that order and then finally executes the generated Luigi file.

### Component Specification
* Input Arguments:
   * Link File Path
   * Configuration File Path
* Output:
   * None
* Generates
   * All of the Pipeline Output Files