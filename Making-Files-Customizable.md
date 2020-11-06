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
 At the beginning, you need to insert this line:
 ```
// ns__file {{fileInfo}}
```

But you could also create a partial for it, and call it, e.g.
```
{{> START_OF_FILE this}}
```
That would allow you to have some other standard stuff that always appears.

See a [sample file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/static/modal.hbs) with such a partial.

Then you can create your START_OF_FILE partial in `START_OF_FILE.hbs` and put it into the `partials` dir.  See this [sample partial](https://github.com/YizYah/basicNsFrontTemplate/blob/master/partials/START_OF_FILE.hbs)

# Marking up the Text
In every hbs file, you can specify sections and custom areas that you want to produce.  As stated above, you should become familiar with [safe custom code](Safe-Custom-Code).

## Sections
To create a section, you must place delimiters at the beginning and the end, like this:
```
// ns__start_section {{fileInfo}}, loc: <section>
...
// ns__end_section {{fileInfo}}, loc: <section>
``` 
You are allowed to embed as many levels of nested sections as you'd like.

The ideal is to have several layers of nesting, so that your user will be able to replace with the finest granularity possible.  See the format in [safe custom code](Safe-Custom-Code). The name of each section must be unique in any given .hbs file.

As a general rule, you should try to have most or all of the code inside of sections, so that someone can always modify parts of the code and still use the app.  

 
Of course, some parts of the code would be dangerous to expose to replacement. Common sense is the best guide.
 
 ## Creating Custom Locations
 Anywhere styling is used, or anywhere else where you think that custom code is likely to be added, you should insert custom code sections.  It's always better that your users be able to use custom code than to simply replace a section, because custom code sections are unlikely to be affected as much as section replacements when the ns file or the template change in the future.  See the format in [safe custom code](Safe-Custom-Code). The name of each custom section must be unique in any given .hbs file.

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
You can simply turn it into a custom region `<location>` by inserting `// ns__custom_start {{fileInfo}}, loc: <location>` before and ``// ns__custom_end {{fileInfo}}, loc: <location>``:
```
  // ns__custom_start {{fileInfo}}, loc: styling
  // change styling here
  margin: 2em;
  padding: 1.5em;
  border: none;
  border-radius: 5px;
  background-color: #f5f5f5;
  // ns__custom_end {{fileInfo}}, loc: styling
```
You can name the location whatever you want, but it must be unique for that file.

# Languages with Different Comment Delimiters
If you use a language with delimiters other than `//` and `/*...*/` you must embed the ns-flip delimiters within a comment.  That may be fixed in a future version.

For an example, see the [sample README.md](https://github.com/YizYah/basicNsFrontTemplate/blob/master/standard/README.md.hbs) in the sample template.

For instance, in markdown one way to comment is
```

 [//]: # ()
``` 
> **_Note_** You must have an empty line (or the beginning of the file) before it, and you cannot have empty lines or a closing paren inside such a markdown comment.

That way seems to be the most platform independent. 

So the start of a custom section in a markdown file could be this:
```
[//]: # (
// ns__custom_start {{fileInfo}}, loc: content
)
```
