# Running the Pipeline

In one tab (as `luigid` blocks, and `luigid --background` is a pain to kill)

-- Command Line --

**$ luigid**

In a separate tab

-- Command Line --

**$ cd example**

**$ orchard template link.yaml**

Fill in the configuration file that was generated using the first infile as

'test_files/a.txt'

**$ orchard build link.yaml config.yaml**

Then launch the generated luigi python file using the following command:

(This will eventually not be necessary)

**$ orchard launch test.py ModuleThree**

