---
**_WARNING_** This is Version 1.X documentation.  Please see the [latest version documentation](https://ns-flip.nostack.net/)!
---

A template is a directory with certain expected files and folders.

If you are following the [steps for creating templates](Creating-Templates), you should have defined `$TEMPLATE` as a variable for a directory.

# Creating The Directories
Now you add the basics to the template.  
```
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
Then you can return to [steps for creating templates](Creating-Templates#createTemplateDir), but if you haven't already you might read the section below for an overview.

# Understanding the Folders
Those are the essential ingredients to a template:
1. `standard` contains a directory that forms the basis for any code base directory that will be created from your code.  The standard files  and folders will always be there.  Every file is a handlebars file, and should contain an `.hbs` extension.
2. See [partials](Handlebars-in-ns-flip#partials) for an understanding of the `partials` directory. 
3. See [helpers](Handlebars-in-ns-flip#helpers) for an understanding of the `helpers` directory.
4. The `static` directory contains any handlebars files used for generating `static` files.
5. A `generic.hbs` handlebars file is the basis for any dynamic files generated.  (NOTE: a `dynamic` folder is planned, thereby allowing to have multiple dynamic file templates.  At present, you can [use partials and conditionals](Handlebars-in-ns-flip#conditional_branching) to generate what you need.)
6. The `sample.ns.yml` should contain an [ns file](NS-File) that will be the initial one received by users of your template.  It should ideally show what your template can do.
7. The `README.md` file describes the template.
8. The [config file](Config-File) `config.yml` file tells about the various configurations.

