Building Code Bases with Templates
-----------------------------------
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
TEMPLATE_DIR=~/projects/nsBasicTemplate
STARTER_DIR=~/temp/baseapp4
ns newstarter -t <template> -s <starter>
```
Warning: for some templates, creating the starter can take a while. A template may run a number of steps including installations.

Note that you should create a new starter any time your template is updated.  You can generate as many projects as you like from the same starter.  Actually, you can modify the starter directly yourself, and the modifications will propogate to generated code, but we recommend against that, because any changes that you make will be lost when you update it.

4. Generate a code base:
```
CODE_DIR=~/temp/multitask4
ns generate -c $CODE_DIR
```

5. Read the instructions provided by your template.  Minimally, your template README should tell you any unique data that needs to be contained in your ns file.

6. Edit the `ns.yml` file in the `$CODE_DIR/meta` directory.  That is a yaml file.  If you have not worked with yaml files, take a minute to [learn YAML](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).
  
    a. You need to replace `myApp` with the name that you want, and if necessary globally replace `user` with whatever you want for the user for that app, e.g. `buyer`.
    
    b. You need to create a set of units under
     `units`. The semantic meaning of a unit will vary depending upon the template, but you can roughly think of them as pages or screens in your app. Each one must have a `hierarchy` of data types.  See [Creating a Data Type Hierarchy](##Creating a Data Type Hierarchy) below.
6. Call `nsfront makecode -a <app dir>` to generate your app code according to the template.
7. In your `ns.yml` file is a path from your directory root specified in `dirs.custom`.  It may simply be `src/custom`.  You can put any code or other files into that file, and add as many directories as you'd like. 
8. Any custom modifications to code must conform to the [NoStack Front End Guidelines](https://bit.ly/nsFrontEndRules) or it will be lost when you update the template.
9. It is a good practice to run `nsfront test -a <appDir>` regularly, maybe before pushing.
10. You can update or replace the template whenever you like. Common sense dictates that you should push to a safe branch before you do so, and make sure to run `nsfront test -a <appDir>` first to be certain that your custom changes are safe.  Then, you can update `template.dir` in the `ns.yml` file, or simply replace the template in its current directory.  Finally, run `nsfront makecode` as before. 

##Creating a Data Type Hierarchy

### Intro to Units
A unit is a building block for a dynamic UI.  It's typically a query to the back end.

An `ns.yml` for an app contains the `units` section. It is an object of units, each of which contains a `hierarchy` of data types.  

Here's a typical unit specification in the `ns.yml` file:
```
  products:
    hierarchy:
      constrain#seller:
          create#product:
              create#spec:
                  create#details: null
              create#location: null
```
First note that every string to describe a data type contains a pound sign ('#") as a delimiter.  

* To the left of the pound sign is the name of a type of data node permitted by the template.  In this case, the template allows for at least 2 types of data nodes: `constrain` and `create`.  (The template specifies types of files generated for each.).  
* To the right of the pound sign is the name of the data type.  

Each data type in the hierarchy contains as a value it's children.  If there are no children, the value is `null`.  So for instance, in this case a `seller` has `products`, which have `specs` that have `details`.  In addition, `products` have `locations` where they are sold. 

An important constraint is that in a given unit's hieararchy each data type appears only once.  

You can, of course, start simple and build them up.  Any time you like, you can call `makecode` and it will modify the code that you have so far to include changes to your units and their hierarchies.

To create a hierarchy, think in terms of what you want to display.  If for instance you expect to show a list of watches as the highest level of a UI unit, then your hierarchy should be rooted in watches.  Maybe for each watch you will have a list of sellers.  
```
catalog:
    hierarchy:
        watch:
            store:
                location: null
                hours: null
                phone: null
        cost: null
```
Look in the README file of your template for information about the types of elements used.

But if you want the sellers to be shown on the top with the watches that they carry, then you'd reverse that.
 
```
catalog:
    hierarchy:
        store:
            location: null
            hours: null
            phone: null
            watch
                cost: null
```
You can extend a hierarchy as many levels deep as you like.  When a type has no child types, it should receive the value of null.

### Data Types
Note that nothing is stated in the hierarchy about data type.  By default, everything is a string.  Other types may be supported by specific templates and by various frameworks.  For instance, the NoStack backend currently supports strings, numbers, booleans and sets.

By default, everything is a string.  When you want to generate a backend as well, you need to provide more information. A template may also support multiple data types.

To start, you can try producing something with just strings.  In addition to the required `hierarchy`, a unit specification may also include a `properties` section that specifies various properties for data types.  For instance, the following exerpt from an `ns.yml` file shows that for the type `done` the data type is `boolean`.
```
    properties:
        done:
            dataType: boolean
```

### Joins 
More complex interfaces can be built with joining units, which provides complete querying expressive power if the template is used for connecting to an actual backend.

[//]: # (add)


# Creating Templates
See our [Sample Template](https://github.com/YizYah/basicNsFrontTemplate) for a model.

Note that to create templates, you have to know the basics of the templating language [Handlebars](https://handlebarsjs.com/guide/).  (It's a very simple language to learn.)

It will take a bit of effort to generate your first template, but once you get the hang of it it's not that difficult and lets you build powerful tools.

## Create Basic Directories
1. Create a new template directory
2. add your basic directories and files
```
TEMPLATE_DIR=~/templates/myTemplate

cd $TEMPLATE_DIR
mkdir standard
mkdir partials
mkdir helpers
touch config.yml
touch generic.hbs
touch sample.ns.yml
```

## Start with Standard Files
1. Select code for a sample app or something that you want to template from working.
2. append to every standard file (that will appear in every code base generated from your template) an ".hbs" extension.  (E.g. a file named `index.js` becomes `index.js.hbs`.)

## Marking up the text
 In every hbs file, you can specify sections and custom areas that you want to produce.

### File identification 
 At the beginning, you need to insert this line:
 ```
// ns__file {{fileInfo}}
```
But you could create a partial for it, and call it, e.g.
```
{{> START_OF_FILE this}}
```

Then you can create your START_OF_FILE partial in `START_OF_FILE.hbs` and put it into the `partials` dir.  (See the sample template for an example.)

## Create `config.yml`
Copy something like this sample into config.yml:
```
name: <template name>
version: 1.0
category: <Frameworks for usage e.g. React & Nostack>

dirs:
  components: src/components
  queries: src/components/source-props
  custom: src/custom

componentTypes:
  creation:
    suffix: CreationForm
    singular: true
  list:
    singular: false
  single:
    singular: true

dataFunctionTypes:
  selectable:
    components:
      - list
      - single
    requiresSource: true
    nodeType: selectable
  constrain:
    components: null
  create:
    components:
      - list
      - single
      - creation
  use:
    components:
      - list
      - single
    requiresSource: true
  property:
    components:
      - list
      - single
```
* The three dirs are all relative to the code base generated by users of your app. `components` is where any dynamically generated components will be.  `custom` is a place where they can put additional custom code. `queries` is optional if you will be requiring queries to a backend.
* `componentTypes`
* `dataFunctionTypes`


## Create Dynamic Data
### Supported Data

1. Create a `partials` directory.
2. Identify types of dynamic files that you are using.

Move from the 
5. remove any files for data components--those you will have to reproduce based on dynamic data.  But everything that remains is your standard files.


Then 

It's also helpful to understand clearly that ns-flip templates generate two types of files:
1. _type files_ are files generated for particular data types in an app's hierarchy.  That hierarchy is dynamically determined from an `ns.yml` file when `nsfront makecode` is run.  For instance, if an app uses watches, there may be a type `watch` in the `ns.yml` file, and there may be multiple component files created for watches, included `Watch.jsx`, `Watches.jsx` and `CreateWatchForm.jsx`.
2. _standard files_ are always generated, regardless of specifics about the app.  So for instance every app may contain a standard file `client.js`.

A template is a directory containing the following:
* A `config.yml` file telling various configurations.
* A general file template `generic.hbs` from which files for data are generated (see below).
* a `fileTemplates` directory containing handlebars templates for the standard files. Files should have an `.hbs` extension.  You can create any number of subdirectories.
* An optional `partials` directory containing handebars partials files.  As with `fileTemplates, you can add any number of subdirectories.  NsFront will read in your partials before generating files and you can make reference to them in your template files.
