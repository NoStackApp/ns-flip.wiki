# Getting started
1. Install the cli:
```
npm i -g ns-flip
```

2. Install your template.  For instance, say you want this [sample template](https://github.com/YizYah/basicNsFrontTemplate):
```
cd ~/projects
git clone git@github.com:YizYah/basicNsFrontTemplate.git
```
will install the template at `~/projects/nsBasicTemplate`.  

3. Create your starter
```
TEMPLATE=~/projects/nsBasicTemplate
STARTER=~/temp/baseapp4
ns newstarter -t <template> -s <starter>
```
Warning: for some templates, creating the starter can take a while. A template may run a number of steps including installations.

Note that you should create a new starter any time your template is updated.  You can generate as many projects as you like from the same starter.  Actually, you can modify the starter directly yourself, and the modifications will propogate to generated code, but we recommend against that, because any changes that you make will be lost when you update it.

4. Create a first code base and generate code to it:
```
CODE_DIR=~/temp/multitask4
ns newcode -c $CODE_DIR -s $STARTER
ns generate -c $CODE_DIR
```

5. Read the instructions provided by your template.  Minimally, your template README should tell you any unique data that needs to be contained in your ns file.

6. Edit the `ns.yml` file in the `$CODE_DIR/meta` directory.  That is a yaml file.  If you have not worked with yaml files, take a minute to [learn YAML](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).
  
    a. You need to replace `myApp` with the name that you want, and if necessary globally replace `user` with whatever you want for the user for that app, e.g. `buyer`.
    
    b. You need to create a set of units under
     `units`. The semantic meaning of a unit will vary depending upon the template, but you can roughly think of them as pages or screens in your app. Each one must have a `hierarchy` of data types.  See [Creating a Data Type Hierarchy](##Creating a Data Type Hierarchy) below.
6. Call `ns newcode -c $` to generate your app code according to the template.
7. In your `ns.yml` file is a path from your directory root specified in `dirs.custom`.  It may simply be `src/custom`.  You can put any code or other files into that file, and add as many directories as you'd like. 
8. Any custom modifications to code must conform to the [NoStack Front End Guidelines](https://bit.ly/nsFrontEndRules) or it will be lost when you update the template.
9. It is a good practice to run `ns test -a <appDir>` regularly, maybe before pushing.
10. You can update or replace the template whenever you like. Common sense dictates that you should push to a safe branch before you do so, and make sure to run `ns test -a <appDir>` first to be certain that your custom changes are safe.  Then, you can update `template.dir` in the `ns.yml` file, or simply replace the template in its current directory.  Finally, run `ns makecode` as before. 
