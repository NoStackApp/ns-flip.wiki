---
**_WARNING_** This is Version 1.X documentation.  Please see the [latest version documentation](https://ns-flip.nostack.net/)!
---


[![Create Setup Sequence With ns-flip 1.6 Templating010394](http://img.youtube.com/vi/2sb2SbRRoPk/0.jpg)](http://www.youtube.com/watch?v=2sb2SbRRoPk)


There are three steps to make a file customizable.  This applies to any generated file.  

That includes [standard, custom and dynamic](Classifying-Files) files.

# Put File Extension into Filter
You need to add to your config file a filter `format.customFileFilter` for file types, e.g.
```
format:
  customFileFilter: '*.{js,jsx,md}'
```
This example from the [sample config file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/config.yml) indicates that all javascript and markdown files will be searched by `ns-flip` for custom code when running `test` or `generate`.

See [Custom File Filter](Config-File#custom-file-filter) for more information.

# File Identification 
 Somewhere in the file (typically at the very top) you currently need to insert this file identifier:
 ```
{{nsFile}}
```
That requirement will probably disappear soon.

You also can insert the partial generated automatically if you ran `ns newtemplate`:
```
{{> START_OF_FILE this}}
```
You can also edit that file at `$TEMPLATE/partials/START_OF_FILE.hbs`.  That allows you to have some other standard stuff that always appears.

> **_WARNING_** that partial is currently intended for languages that permit a multilined comment delimited with `/* ... */`.

See this [sample partial](https://github.com/YizYah/basicNsFrontTemplate/blob/master/partials/START_OF_FILE.hbs) used in a [sample template file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/static/modal.hbs) with such a partial.


# Marking up the Text
In every hbs file, you can specify sections and custom areas that you want to produce.  As stated above, you should become familiar with [safe custom code](Safe-Custom-Code).

 ## Creating Custom Locations
 Anywhere  you think that custom code is likely to be added, you should insert custom code locations.  To do so, simply insert
 ```
 {{custom <locationName>}}
 ```  
 into the template.
 
 It's always better that your users be able to use custom code than to simply replace a section, because custom code sections are unlikely to be affected as much as section replacements when the ns file or the template change in the future.  See the format in [safe custom code](Safe-Custom-Code). The name of each custom section must be unique in any given .hbs file.

 ## Default Code
 `ns-flip` does not have a separate delimiter for a default section, because you can achieve the same effect by placing a custom delimiter around the default text.
 
 For instance, if you want the following to be a default styling:
 ```
  margin: 2em;
  padding: 1.5em;
  border: none;
  border-radius: 5px;
  background-color: #f5f5f5;
```
You can simply turn it into a custom region `<location>` by inserting `{{customStart <location>` before and `customEnd <location>` afterward:
```
  {{customStart styling}}
  // change your styling here!
  margin: 2em;
  padding: 1.5em;
  border: none;
  border-radius: 5px;
  background-color: #f5f5f5;
  {{customEnd styling}}
```
You can name the location whatever you want, but it must be unique for that file.  If you ever decide to remove the default, you can reduce the whole section to a standard custom location section:

  ```
  {{custom styling}}
  ```

## Sections
To create a section, you must place delimiters at the beginning and the end, like this:
```
{{start <section>}}
...
{{end <section>}}
``` 

For instance, to create a section `imports`, you would insert `{{start imports}}` before the imports and `{{end imports}}` after them.

You are allowed to embed as many levels of nested sections as you'd like.

The ideal is in fact several layers of nesting, so that your users will be able to replace one the finest granularity possible.  See the format in [safe custom code](Safe-Custom-Code). The name of each section must be unique in any given .hbs file.

As a general rule, you should try to have most or all of the code inside of sections, so that someone can always modify parts of the code and still use the app.  
 
Of course, some parts of the code would be dangerous to expose to replacement. Common sense is the best guide.
 
# Languages with Different Comment Delimiters
If you use a language with delimiters other than `//` and `/*...*/` you must embed the ns-flip delimiters within a comment.  That may be fixed in a future version.

For an example, see the [sample README.md](https://github.com/YizYah/basicNsFrontTemplate/blob/master/standard/README.md.hbs) in the sample template.

For instance, in markdown one way to comment is
```

 [//]: # ()
``` 
> **_Note_** You must have an empty line (or the beginning of the file) before it, and you cannot have empty lines or a closing paren inside such a markdown comment.

That way seems to be the most platform independent. 

So the start of a section in a markdown file could be this:
```
[//]: # ( {{start imports}})
```

> **_Note_** An option to specify alternative comment delimiters is planned for `ns-flip`.


> **_Warning_** You cannot call `{{custom <locationName>}}` embedded within a comment, because the entire custom section will become a comment!  Instead, you must use `{{customStart <locationName>}}` and `{{customEnd <locationName>}}`.
