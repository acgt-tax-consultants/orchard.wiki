### Step 1:

Create a Link file that matches the pipeline. This file is in yaml format. You can use the example link file as 
a template or guide to create a new one.

### Step 2:

Once you've created a link file, you run the Orchard command:

"orchard template LinkFileName.yaml"

This creates a template config file that you will need to fill out.

### Step 3:

Once you have filled out the necessary arguments in the config file you will run the Orchard command:

"orchard build LinkFileName.yaml ConfigFileName.yaml"

This validates your config file, making sure that it is in the correct format and matches the link file.

It then creates the Luigi.py file.

### Step 4:

Once you have the Luigi.py file you run the Orchard command:

"orchard launch Test.py ModuleThree"

Test.py is hardcoded right now, it may change later.

ModuleThree represents the last module in the pipeline. If you are using a different pipeline, then replace 

ModuleThree with the last module in your pipeline.
