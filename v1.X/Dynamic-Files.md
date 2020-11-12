---
**_WARNING_** This is Version 1.X documentation.  Please see the [latest version documentation](https://ns-flip.nostack.net/)!
---

# Analyse Repeated Structure of Files
You need to abstract out the general structure of your dynamic components needed.  Subdivide the dynamic files into standard sections and [develop partials](Handlebars-in-ns-flip) for each section.

#  Creating `generic.hbs`
See the [`generic.hbs` sample](https://github.com/YizYah/basicNsFrontTemplate/blob/master/generic.hbs) for a model.

As stated above, the `generic.hbs` is currently used for all generated dynamic files.  That will change soon, but for now you can in fact [use conditional branches](Handlebars-in-ns-flip#conditional-branching) to handle an endless variety of dynamic files from a single Handlebars file.

# Creating Partials
The best bet would be to [create a partial](Handlebars-in-ns-flip#partials) for each section.  Then you may need additional partials called by those. See this [sample partials directory](https://github.com/YizYah/basicNsFrontTemplate/tree/master/partials).
