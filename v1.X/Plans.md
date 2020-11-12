---
**_WARNING_** This is Version 1.X documentation.  Please see the [latest version documentation](https://ns-flip.nostack.net/)!
---

# Immediate Plans
* Copy over the custom directory when regenerating. [That is an active issue.]
* Add a default test before generating unless `--force` is used
* Allow sample.custom.json for a starter.  A starter could optionally be a fully customized app.
* Remove the extra tags in custom delimiters (They are no longer necessary in the current implementation)
* Allow the template to specify comment delimiters.  (Currently, the languages must support at least one of the comment formats of javascript (that is, `// comment` or `/* comment */`) or embed them within additional comment delimiters).
* Templates should contain precise specification of frameworks supported and code sections, so that different templates can be compared for compatibility.  That way, if a project's code base was generated with one template, it could be moved over to other compatible templates.
* A searchable repository of templates.
* A new command `ns checkVersion -t <template>` which checks for updates.
* Commands to simplify creation of templates from sample code.
* Instructions for using a template added to the `meta` directory.
* Input fields in `ns.yml` files to accept fields defined in another file. 
* `ns.yml` interactive generator.
* Add to config a `vars` list that allows for various variables in `placeholderAppCreation`.  Currently, just `$appDir` is supported. 


# Suggestions
Please [send suggestions](https://spectrum.chat/ns-flip/ideas?tab=posts) in our Spectrum community.
