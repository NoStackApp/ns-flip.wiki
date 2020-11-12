---
**_WARNING_** This is Version 1.X documentation.  Please see the [latest version documentation](https://ns-flip.nostack.net/)!
---

To build a code base from a template:
![steps](images/base-code-steps.png)

# Create Starter and Code Base
1. You can either keep using `npx ns-flip` or you can install the cli and just use `ns` for every call:
    ```
    npm i -g ns-flip
    ```
    Installing it globally will make it faster.  On the other hand, you won't automatically have the latest version of `ns-flip` when you use it.  The example below assumes that it has been installed.

2. Install your template.  For instance, this [sample template](https://github.com/YizYah/basicNsFrontTemplate) is used in the examples below.:
    ```
   mkdir ~/ns
   TEMPLATES=~/ns/templates
   mkdir $TEMPLATES
   cd $TEMPLATES
   git clone git@github.com:YizYah/basicNsFrontTemplate.git
   TEMPLATE=$TEMPLATES/basicNsFrontTemplate
    ```

3. Create your starter
   ```
   STARTERS=~/ns/starters
   mkdir STARTERS
   STARTER=$STARTERS/basicStarter
   ns newstarter -t <$TEMPLATE> -s <$STARTER>
   ```
   
    >   **_Warning_**: for some templates, creating the starter can take a while. A template may run a number of steps including installations.
    
    Note that you can generate as many code bases as you like from the same starter.

4. Create a first code base:
    ```
   PROJECT_NAME=multitask
   
    CODE=~/temp/$PROJECT_NAME
    ns newcode -c $CODE -s $STARTER
    ```

# Update Ns File 
The [ns-file](NS-Files) tells what you need to customize your base code.
1. Open your default ns file (`$CODE/meta/ns.yml`).  Also read the instructions provided by your template.  Minimally, your template README should tell you any unique data that needs to be contained in your ns file.

2. You could optionally try just generating the code immediately to see what is produced from the default ns file:
    ```
    ns regenerate -c $CODE
    ```
    Hopefully, your template designer gives you a decent sample to showcase key functionality.
    
3. Edit the ns file to suit your needs for the code base.  If you have not worked with yaml files, you may want to take a minute to [learn YAML](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html). See [NS Files](NS-Files) to understand the file.
 
# Regenerate Code Base 
```
ns regenerate -c $CODE
```
The code is now ready for [adding custom code](Adding-Custom-Code).

# Updating the Starter
Note that you should create a new starter any time you update your template.  

Actually, you _can_ modify the starter directly yourself, and the modifications will propagate to generated code. But we recommend against that, because any changes that you make will be lost when you update it. 

One exception is changing the default ns file if you plan to make several code bases from the same starter.  There should be no harm in that, but remember that you'll have to copy your modified ns file to the new starter.
 
> **_NOTE_**: you **must** call `ns generate -c $CODE` every time your starter or ns file change! 

You can create a new directory for each starter if you want to maintain versions.  **_Warning_**: update the starter location (`starter: $STARTER`) in the ns file for `$CODE` before calling `ns generate`!

# Support
If you have any problems, please feel free to [ask for help on our community](https://spectrum.chat/ns-flip/support?tab=posts). Feel free to message us individually.
