In short, to build a code base:
 1. create a starter from a template and a code base from the starter; 
 2. update the ns file (`meta/ns.yml`) as necessary; 
 3. generate.

![steps](images/base-code-steps.png)

# Create Starter and Code Base
1. You can either keep using `npx ns-flip` or you can install the cli:
    ```
    npm i -g ns-flip
    ```
    It will be a bit faster if it's installed globally.  On the other hand, you won't automatically have the latest version of `ns-flip`.

2. Install your template.  For instance, say you want this [sample template](https://github.com/YizYah/basicNsFrontTemplate):
    ```
    cd ~/templates
    git clone git@github.com:YizYah/basicNsFrontTemplate.git
    ```

3. Create your starter
    ```
    TEMPLATE=~/templates/basicNsFrontTemplate
    STARTER=~/starters/basicStarter
    ns newstarter -t <template> -s <starter>
    ```
    Warning: for some templates, creating the starter can take a while. A template may run a number of steps including installations.
    
    Note that you can generate as many code bases as you like from the same starter.

4. Create a first code base:
    ```
    CODE=~/temp/multitask4
    ns newcode -c $CODE -s $STARTER
    ```

# Update Ns File 
1. Open your default ns file (`$CODE/meta/ns.yml).  Also read the instructions provided by your template.  Minimally, your template README should tell you any unique data that needs to be contained in your ns file.

2. You could optionally try just generating the code immediately to see what is produced from the default ns file:
    ```
    ns generate -c $CODE
    ```
    Hopefully, your template designer gave you a decent sample to showcase key functionality.
    
3. Edit the ns file to suit your needs for the code base.  The ns file is a yaml file.  If you have not worked with yaml files, take a minute to [learn YAML](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html). See [NS Files](NS-Files) for a guide to the contents.
 
# Regenerate Code Base 
```
ns regenerate -c $CODE
```
The code is now ready for [adding custom code](Adding-Custom-Code).

# Updating the Starter
Note that you should create a new starter any time you update your template.  

Actually, you _can_ modify the starter directly yourself, and the modifications will propagate to generated code. But we recommend against that, because any changes that you make will be lost when you update it. 

One exception is changing the default ns file.  There should be no harm in that, but remember that you'll have to copy your modified ns file to the new starter.

 
> **_NOTE_**: you **must** call `ns generate -c $CODE` every time your starter or ns file change! 

You can create a new directory for each starter if you want to maintain versions.  But remember to update the starter location (`starter: $STARTER`) in the ns file before calling `ns generate`.

# Support
If you have any problems, please feel free to [ask for help on our community](https://spectrum.chat/ns-flip/support?tab=posts). Feel free to message us individually.
