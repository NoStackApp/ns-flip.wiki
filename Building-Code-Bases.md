In short, to build a code base:
 1. create a starter from a template and a code base from the starter; 
 2. update the ns file (`meta/ns.yml`) as necessary; 
 3. generate.

# Getting started
1. Install the cli:
```
npm i -g ns-flip
```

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

You can generate as many code bases as you like from the same starter.

# Generating Code
1. Create a first code base:
```
CODE=~/temp/multitask4
ns newcode -c $CODE -s $STARTER
```

2. Open your default ns file (`$CODE/meta/ns.yml).  Also read the instructions provided by your template.  Minimally, your template README should tell you any unique data that needs to be contained in your ns file.

3. You could optionally try just generating the code immediately to see what is produced from the default ns file:
```
ns generate -c $CODE
```
Hopefully, your template designer gave you a decent sample to showcase key functionality.

4. Edit the ns file to suit your needs for the code base.  The ns file is a yaml file.  If you have not worked with yaml files, take a minute to [learn YAML](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html). See [NS Files](NS-Files) for a guide to the contents.
  
5. Generate the new code base:
```
ns generate -c $CODE
```
The code is now ready for adding custom code.

You should be able to hand off the custom code development to someone else, as long as they read about [Adding Custom Code](Adding-Custom-Code).

# Updating the Starter
Note that you should create a new starter any time you update your template.  

Actually, you _can_ modify the starter directly yourself, and the modifications will propagate to generated code. But we recommend against that, because any changes that you make will be lost when you update it. One exception is changing the default ns file--there should be no harm in that.

But, you **must** call `ns generate -c $CODE` every time your starter or your ns file change! 

You can create a new directory for each starter if you want to maintain versions.  But remember to update the starter location (`starter: $STARTER`) in the ns file before calling `ns generate`.

# After Adding Custom Code
`ns generate` continues to work as before with custom code, but make sure to run `ns test -c $CODE` first to ensure that the custom code conforms to the [safe custom code guidelines](Safe-Custom-Code).

If you have any problems, please feel free to [ask for help on our community](https://spectrum.chat/ns-flip/support?tab=posts).
