The [ns-flip](https://github.com/NoStackApp/ns-flip) CLI supports applying templates to the same code base multiple times without losing custom changes.  That divides up code maintenance.  A developer of a site can focus entirely on custom content and a template maintainer can handle the large architecting and package updates.

# Uses
There are a few use cases for this.  Perhaps you want to...
* promote a particular framework or tool with templates.
* regularly create very similar code bases.  For instance, an app developer.  This makes new creation faster and maintenance simpler.
* have others to modify and update your code.  If you use an updatable template, you reduce considerably the level of training needed by a person to modify legacy code.  Rather than having to hire someone capable of architecting it, you can hire a basic developer at a fraction of the cost.  They will have to understand much less, and they can do a lot less damage, because their code is limited to designated custom locations.

# Documentation
From these use cases, we see three roles, each with their own documentation:
1. A [Adding Custom Code](https://github.com/NoStackApp/ns-flip/wiki/Creating-Custom-Code)
2. A [Building a Code Base](https://github.com/NoStackApp/ns-flip/wiki/Building-Code-Bases)
3. A [Creating Templates](https://github.com/NoStackApp/ns-flip/wiki/Creating-Templates)


# Using Templates
Here is a sample session where a code base is generated from a template for an app.  A lot of these steps should only be done once.

```
TEMPLATE_DIR=~/projects/nsBasicTemplate
STARTER_DIR=~/temp/baseapp4
CODE_DIR=~/temp/multitask4

npm i ns-flip
nsfront newstarter -t $TEMPLATE_DIR -s $STARTER_DIR
nsfront generate -c $CODE_DIR
nsfront generate -c $CODE_DIR
```

To delete prior to starting over:
```
sudo rm -r $CODE_DIR
sudo rm -r $STARTER_DIR
cd ~/temp
nsfront newstarter -t $TEMPLATE_DIR -s $STARTER_DIR
nsfront newapp -t $TEMPLATE_DIR -a $STARTER_DIR
nsfront newapp -t $TEMPLATE_DIR -a $CODE_DIR -b $STARTER_DIR
cd $CODE_DIR

sudo rm -r $CODE_DIR
mv $CODE_DIR.old $CODE_DIR

```https://github.com/NoStackApp/ns-flip/wiki/Building-Code-Bases

Follow these steps:
1. You will need to install `ns-flip` globally: `npm i ns-flip`. 
2. Clone the template that you want to use to your local.
3. Call `nsfront newapp -t <template dir> -a <placeholder app directory>` and the placeholder app will be created wherever you specified. This step may take some time (for instance, if the template has to install a lot of packages).
4. Edit the `ns.yml` file in the "meta" directory.  That is a yaml file.  If you have not worked with yaml files, you should take a minute to search them and learn their syntax.
  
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

#Working with Test Results
The diff files in `<appPath>.test/diffs` show a number of problems.  If you understand what's happening, the solutions are usually straightforward, but it may seem confusing at first. 

It helps to understand clearly that your code files in `<appPath>/src/components` are being compared to generated versions in `<appPath>.test/src/components`.  You may want to learn the basics of `diff` outputs if you haven't already.

The problems (and their likely causes and solutions) are shown below.  They can be one of the following:
1. There are lines in the generated test code that do not appear in yours.  That would indicate that you removed some code, or that something in the version of your ns-flip is more uptodate than the version used to generate your code.  The solution is to add those lines to your code in the line number indicated, and then to try the test again.
2. Your code has lines not in the generated code.  That usually indicates that you added code in places not permitted in the code.  You need to insert all of your custom code in ns-custom areas, or to replace a section of the generated code using the "replacement" delimiter.  It's always preferred to place code into a custom area rather than replacing, but if you must then replacement works.  
3. Your code is simply different.  That situation can arise from one of two situations:
  a. You may simply need to lint your code and remove linting errors.  For instance, it could be that your code using a double quote and the generated code uses a single quote. 
  b. Your code may have missing or altered comment lines for delimiting sections or custom code areas. You may have to look at the generated code a bit to identify the discrepancies.
4. Your code has files that don't appear in the generated code.  You need to move them to the `src/custom` directory.
5. The generated code has files that don't appear in your code.  That normally means that you deleted a generated file.  Technically, that doesn't pose an immediate problem, given that in the worst case a future regeneration of code will add a file.  But the deletion won't last.  Probably there's a better solution by replacement of sections, possibly incorporating code or components programmed within the `src/custom` directory.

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
