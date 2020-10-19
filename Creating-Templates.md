It may take a bit of effort to generate your first template, but once you get the hang of it you can do it fairly quickly.

# What You'll have to know
  1. the basics of the templating language [Handlebars](https://handlebarsjs.com/guide/).  (It's a very simple language to learn.)  Check out [Handlebars in `ns-flip`](Handlebars-in-ns-flip) for what you can do.
  2. the ns [rules for safe custom code](Safe-Custom-Code) so that you will understand how to mark up your template files.
  3. how to create a [ns file](NS-File) and use an ns template so that you can create your sample ns file.

Below we refer to a [sample template](https://github.com/YizYah/basicNsFrontTemplate).

# Steps to Create a Template
Here's a recommended approach to create your first template. We plan to provide a command soon for `ns-flip` to prompt you through the process. 
\
[Note: this documentation is actively under construction. By next week, we should have the details flushed out fully.]

1. Install the cli:
```
npm i -g ns-flip
```
2. set up a few directories to simplify following these instructions:
```
mkdir ~/ns
mkdir ~/ns/templates
mkdir ~/ns/starters
```
3. find a sample code base to serve as a model for your template.  We will call its directory `$SAMPLE` e.g. `SAMPLE=~/projects/latest`.
4. Define $TEMPLATE e.g. `TEMPLATE=~/ns/templates/ns-template-oclifMulti` and then [create the basic directories](#create-basic-directories)
5. Edit your config file `$TEMPLATE/config.yml`.  Add the following, substituting texts as appropriate between less than and greater than signs:
 ```
codeName: <SampleName>

template:
  dir: <$TEMPLATE>
  name: <TemplateName>
  version: 1.0

```
 Follow the instructions in [Placeholder Creation](#placeholder-creation) to come up with a list of programs that you executed and packages you installed to create $SAMPLE.  (If you are using a $SAMPLE that you didn't create, you'll just have to add the packages.) 
6. define a directory (not yet created) `$STARTER` e.g. `STARTER=~/ns/starters/latest`, and then run `ns newstarter -t $TEMPLATE -s $STARTER` and confirm that you are generating into $CODE into $STARTER.  You should get this:
```
? ns newstarter -t $TEMPLATE -s $STARTER
  ✔ Create Starter Directory
  ✔ Execute Pre-Commands
  ✔ Install General Packages...
  ✔ Install Dev Packages...
  ✔ Add Meta-Data
```
7. `diff` the directories $SAMPLE and $STARTER (excluding `node_modules`) to find all of the missing files to add:
```
diff -qr --exclude=node_modules $SAMPLE/ $STARTER/
```
You may have a number of differences that are only due to a different name or something.  Those you can just ignore.  You also should expect to see a `$STARTER/meta` directory that does not exist in your sample app.  But note any new files in `$SAMPLE` and files that are changed.

Here's a very short example:
```
Only in /home/yisroel/ns/starters/latest/: meta
Only in /home/yisroel/ns/samples/latest/src/commands: push.ts
Only in /home/yisroel/ns/samples/latest/src: pushChanges.ts
```

8. from the list of new or changed files, [classify each file](#classifying-files) as standard, custom static or custom dynamic, or not related to the template.

In the above example, `src` has `pushChanges.ts` and `commands/push.ts`.  If a file is just an application-specific command, like `pushChanges`, it will probably have to be placed into a `custom` directory, and is not directly relevant to the creation of the the template.

9. Follow the instructions in [Build the Standard Directory](#build-the-standard-directory) with all of standard files.
10. Follow the instructions in [Create Statuc Data Types](#create-static-data-types) with the static files.
11. Subdivide the dynamic files into standard sections and [develop partials](Handlebars-in-ns-flip) for each section.
12. [Make the dynamic files customizable](#making-files-customizable).
13. Create a sample [ns file](NS-File).
14. Run `ns newstarter` and then `ns generate` and compare results against $SAMPLE. 
15. [Create a README file](#create-a-readme-file).
The rest of this page expands on some details from the above list.

## Create Basic Directories
Define a `$TEMPLATE` directory e.g.
```/home/yisroel/projects/api.wiki/scripts/scriptData/branches.json
TEMPLATE=~/templates/myTemplate
```

Create a new template directory and some basic elements.  [Make sure the parent directory for $TEMPLATE exists before calling this in bash.]
```
mkdir $TEMPLATE
cd $TEMPLATE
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
2. See [partials](Handlebars-in-ns-flip#partials) for an understanding of the `partials` directory. 
3. See [helpers](Handlebars-in-ns-flip#helpers) for an understanding of the `helpers` directory.
4. The `static` directory contains any handlebars files used for generating `static` files.
5. A `generic.hbs` handlebars file is the basic for any dynamic files generated.  (NOTE: a `dynamic` folder is planned, thereby allowing to have multiple dynamic file templates.  At present, you can [use partials and conditionals](Handlebars-in-ns-flip#conditional_branching) to generate what you need.)
6. the `sample.ns.yml` should contain an [ns file](NS-File) that will be the initial one received by users of your template.  It should ideally show what your template can do.
7. The `README.md` file describes the template.
8. The [config file](Config-File.md) `config.yml` file tells about the various configurations.

## Placeholder Creation
`ns-flip` lets you create a "placeholder" builder for whatever type of app you are templating.  It's like `create-react-app` for a React application.  

A big goal of `ns-flip` is to let you have the latest of everything in your stack, so we encourage this approach rather than providing a hardcoded `package.json` file. On the debit side, you need to be sure to update any code if conflicts arise with the latest versions of packages used.

You can place in your config file a `placeholderAppCreation` object, which executes a sequence of commands.  See the [config file for the sample template](https://github.com/YizYah/basicNsFrontTemplate/blob/master/config.yml).

There are three keys under `placeholderAppCreation`:
1. **`preCommands`** These get executed automatically in the order that you place them. A `title` will show up when your template user watches the progress from the command prompt.  `file` is the name of the command or bash script that you want to execute.  (Note: `npx` is used in the sample because it's better to get the latest version of a tool just in that session.)  `arguments` is of course the list of arguments passed in to the command.
2. **`mainInstallation`** This is an array of packages that get installed by `npm`.
3. **`devInstallation`** An array of packages that get installed by `npm` for dev.

## Classifying Files
`ns-flip` supports any combination of three types of files:
* **standard**: the same file will appear (but maybe with custom sections) in every generated code base.
* **custom static**: the number of files will vary from code base to code base, but are static.
* **custom dynamic**: the number of files will vary even within a single code base, being determined dynamically.

If the classification of files in a sample code base that you are templating confuses you, ask these 3 questions.
[1] Is exactly one of this file going to be in every generated code base?
    If so, then its standard.
[2] Will the template help to generate this file, or is it purely related to the custom logic (e.g. business logic) of the code base?
   If it's purely custom logic, then it's not relevant to the template, and it should be placed into the `custom` directory.
[3] Will the number of this type of file be known without a dynamic query to a server?
    Is so, then it's static.  Otherwise, it's dynamic.

## Build the Standard Directory
The `standard` directory gets reproduced into a starter by `ns-flip`.  It consists of a hierarchy of subdirectories and handlebars files.

The handlebars files should contain the name of the file to generate with an appended `.hbs` extension (for instance, `App.jsx.hbs` will generate an `App.jsx` file.

1. copy the directories needed to reach all standard files.  
2. Copy each standard file into the directory needed, remembering to append `.hbs`.
3. You can then [make them customizable](#making-files-customizable).

## Making Files Customizable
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
 In every hbs file, you can specify sections and custom areas that you want to produce.  As stated above, you should become familiar with [safe custom code](Safe-Custom-Code).  As a general rule, you should try to have most or all of the code inside of sections, so that someone can always modify parts of the code and still use the app.  But of course common sense is the best guide.  Some parts of the code would be dangerous to expose to replacement.
 
 ### Default Code
 `ns-flip` does not have a separate delimiter for a default section, because you can achieve the same effect by placing a custom delimiter around the default text.
 
 For instance, if you want the following to be a default styling:
 ```
  margin: 2em;
  padding: 1.5em;
  border: none;
  border-radius: 5px;
  background-color: #f5f5f5;
```
You can simply turn it into a custom region:
```
  // ns__custom_start unit: Foo, comp: NyForm, loc: styling
  // change styling here
  margin: 2em;
  padding: 1.5em;
  border: none;
  border-radius: 5px;
  background-color: #f5f5f5;
  // ns__custom_end unit: Foo, comp: MyForm, loc: styling
```
## Create Static Data Types
If your sample that you are templating has a type of file that you want to allow your users to specify statically, do the following:
1. Take a sample copy it to the `static` file as a handlebars file (a name for the abstracted type with a `.hbs` suffix).  For instance, if `$SAMPLE/src/commands/push.ts`) could be called a `command`, then you could create a `$TEMPLATE/static/command.hbs` file from it.
2. add the name under `static` to the config file:
```
static:
  command:
    suffix: '.ts'
```  
3. make sure that you've got a `static` directory in `dirs` e.g.:
```
dirs:
  static: src/static
``` 
4. You can modify the handlebars file to make it customizable, and also to use any of the `ns-flip` context that you need to generate the file correctly, e.g. the name.

## Create Dynamic Data Template Files
Similarly, look at your sample dynamic files. You need to abstract out the general structure of your dynamic components needed and to develop partials for general sections.  See the [Sample Template](https://github.com/YizYah/basicNsFrontTemplate) for a model.



## Create Dynamic Data Template Files
Similarly, look at your sample dynamic files. You need to abstract out the general structure of your dynamic components needed and to develop partials for general sections.  See the [Sample Template](https://github.com/YizYah/basicNsFrontTemplate) for a model.

As stated above, the `generic.hbs` is currently used for all generated dynamic files.  That will change soon, but for now you can in fact used conditional branches to handle an endless variety of dynamic files from a single handlebars file.

## Creating Sections
Devide up your code as much as possible into sections.  Inevitably, your users will sometimes need to replace sections.  The ideal is to have several layers of nested sections, so that they will be able to replace with the finest granularity possible.  See the format in [safe custom code](Safe-Custom-Code). The name of each section must be unique in any given .hbs file.

## Creating Custom Sections
Anywhere that styling is used, or anywhere else where you think that custom code is likely to be added, you should insert custom code sections.  It's always better that your users be able to use custom code than to simply replace a section, because custom code sections are unlikely to be affected as much as section replacements when the ns file or the template change in the future.  See the format in [safe custom code](Safe-Custom-Code). The name of each custom section must be unique in any given .hbs file.

# Create a README File
As of today, your README is the way that template users will know what to put into their ns file.  (An automatically generated file in the `meta` directory is also planned.)  So you need to be sure to tell them minimally:
* Data Type Categories
* Required Inputs
* Anything else they should know to get the template to work.

Here is a (sample README)[https://github.com/YizYah/basicNsFrontTemplate/blob/master/README.md]

