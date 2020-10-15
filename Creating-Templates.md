See our [Sample Template](https://github.com/YizYah/basicNsFrontTemplate) for a model.

Note that to create templates, you have to know:
  1. the basics of the templating language [Handlebars](https://handlebarsjs.com/guide/).  (It's a very simple language to learn.)
  2. how to create a [ns file](NS-File) and to use an ns template
  3. the ns [rules for safe custom code](Safe-Custom-Code) so that you will understand how to mark up your template files.

It may take a bit of effort to generate your first template, but once you get the hang of it it's not that difficult.

# Use of Handlebars
`ns-flip` provides the full use of the [just-handlebars-helpers](https://www.npmjs.com/package/just-handlebars-helpers) package for the sake of basic conditions. For instance, that permits you to check a value in your context and conditionally branch.  

You also have access everywhere to the full list of partials and helpers in the `partials` and `helpers` directories of your template, as explained below.

# Steps to Create a Template
Here's a recommended approach to create your first template. `ns-flip` may create a command to help prompt you through the process.
1. find a sample code body that you'd like to use as a basis for a template.  We will call its directory `$SAMPLE`.
2. come up with a list of programs that you executed to generate it (e.g. create-react-app) and any other packages that would have to be installed.  Install them in a folder `$TEMPLATE`. Record the list precisely--it will become a part of your template inside of the `config.yml` file.
3. `diff` the directories (excluding `node_modules`) and create a list of files.
4. from that list, [classify each file](#classifying-files) as standard, custom static or custom dynamic.
5. [Create the basic directories](#create-basic-directories)
6. [Build the Standard Directory](#build-the-standard-irectory) with all of the standard files
7. Build the Static Directory with the static files
8. Subdivide the dynamic files into standard sections and develop partials for each section, using conditional branching based on classification of the files needed, which will be contained in the context
9. Create the Config file (`config.yml).  Add the list of programs from step 2 as `placeholderAppCreation.preCommands` and the list of installed packages as `placeholderAppCreation.mainInstallation` and `.devInstallation` (see the [sample template](https://github.com/YizYah/basicNsFrontTemplate) for a model. 
10. Go through the files in the `standard`, `static`, and `partials` directories and add designated custom code locations based on your best guess of where it would be useful, and in addition make sure that almost everything is contained in sections to allow for replacement as needed.
11. Create a sample ns file.
12. Run `ns newstarter` and then `ns generate` and compare results against $SAMPLE. 

The rest of this page expands on some details from the above list.

## Classifying Files
`ns-flip` supports any combination of three types of files:
* **standard**: the same file will appear (but maybe with custom sections) in every generated code base.
* **custom static**: the number of files will vary from code base to code base, but are static.
* **custom dynamic**: the number of files will vary even within a single code base, being determined dynamically.

If the classification confuses you, ask these 2 question?
[1] Is exactly one of this file going to be in every generated code base?
    If so, then its standard.
[2] Will the number of this type of file be known without a dynamic query to a server?
    Is so, then it's static.  Otherwise, it's dynamic.


## Create Basic Directories
Create a new template directory and some basic elements.  For instance:
```
TEMPLATE_DIR=~/templates/myTemplate

mkdir $TEMPLATE_DIR
cd $TEMPLATE_DIR
mkdir standard
mkdir partials
mkdir helpers
mkdir static
touch config.yml
touch generic.hbs
touch sample.ns.yml
touch README.md
```
Those are the essential ingredients to a template:
1. `standard` contains a directory which forms the basis for any code base directory that will be created from your code.  The standard files  and folders will always be there.  Every file is a handlebars file, and should contain an `.hbs` extension.
2. Make sure you understand what Handlebars "partials" are.  The `partials` directory can have any number of subdirectories for the partials.  But, the name of each partial must be unique.  Each partial file should have an '.hbs' extension.
3. You also should know what Handlebars "helpers" are.  The 'helpers' file should contain any helpers that you create.  Since `ns-flip` is written with typescript, your helpers should be in typescript as well, with a `.ts` extension.
4. The `static` directory contains any handlebars files used for generating `static` files.
5. A `generic.hbs` handlebars file is the basic for any dynamic files generated.  [NOTE: a `dynamic` folder is planned, thereby allowing to have multiple dynamic file templates.  At present, you can use partials and conditionals to generate what you need.]
6. the `sample.ns.yml` should contain an ns file that will be the initial one received by users of your template.  It should ideally show what your template can do.
7. The `README.md` file describes the template.
8. A `config.yml` file tells about the various configurations.

## Build the Standard Directory
1. Select code for a sample app or something f* a `fileTemplates` directory containing handlebars templates for the standard files. Files should have an `.hbs` extension.  
* An optional `partials` directory containing handebars partials files.  As with `fileTemplates, you can add any number of subdirectories.  `ns-flip` will read in your partials before generating files and you can make reference to them in your template files.
rom which you want to create a template.  Identify within it the 3 types of files which a template can create:
   * standard (always show up)
   * custom static (any generated code base will have a number of them, but the number will vary for each code base)
   * custom dynamic (code bases will dynamically determine contents based on queries).
2. append to every standard file (that will appear in every code base generated from your template) an ".hbs" extension.  (E.g. a file named `index.js` becomes `index.js.hbs`.)

[A future version of `ns-flip` may contain a command to do this automatically for you.]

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

### Marking up the text
 In every hbs file, you can specify sections and custom areas that you want to produce.  As stated above, you should become familiar with [safe custom code](Safe-Custom-Code).  As a general rule, 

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
* The three dirs are all relative to the code base generated by users of your app. 
  ** `components` is where any dynamically generated components will be.  
  ** `custom` is a place where they can put additional custom code. 
  ** `queries` is optional if you will be requiring queries to a backend.

* `componentTypes`
   [More documentation is planned shortly for component types.]

* `dataFunctionTypes`
   [More documentation is planned shortly for data function types types.]

## Create Static Data Template Files
Now look at your sample static files.  Create types of files that you will offer and insert an `.hbs` file into standard for each.

See more about declaration of static file types in [Static Files](Static-Files).

## Create Dynamic Data Template Files
Similarly, look at your sample dynamic files. You need to abstract out the general structure of your dynamic components needed and to develop partials for general sections.  See the [Sample Template](https://github.com/YizYah/basicNsFrontTemplate) for a model.

As stated above, the `generic.hbs` is currently used for all generated dynamic files.  That will change soon, but for now you can in fact used conditional branches to handle an endless variety of dynamic files from a single handlebars file.

## Creating Sections
Devide up your code as much as possible into sections.  Inevitably, your users will sometimes need to replace sections.  The ideal is to have several layers of nested sections, so that they will be able to replace with the finest granularity possible.  See the format in [safe custom code](Safe-Custom-Code). The name of each section must be unique in any given .hbs file.

## Creating Custom Sections
Anywhere that styling is used, or anywhere else where you think that custom code is likely to be added, you should insert custom code sections.  It's always better that your users be able to use custom code than to simply replace a section, because custom code sections are unlikely to be affected as much as section replacements when the ns file or the template change in the future.  See the format in [safe custom code](Safe-Custom-Code). The name of each custom section must be unique in any given .hbs file.
