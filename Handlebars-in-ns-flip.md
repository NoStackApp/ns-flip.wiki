Once you know the basics of [Handlebars](https://handlebarsjs.com/guide/), the following should be clear.  You need to understand the meaning of partials, helpers, and context.

# Partials
You also have access everywhere to the full list of partials in the `partials` directory.  A partial is specified within a Handlebars file of the same name (not counting the file extension).  You can add as many as you like, and create as many subdirectories as you need.  But, there are two naming constraints:
1. The name of each partial must be unique.  
2. Each partial file should have an '.hbs' extension.
 
[This example](https://github.com/YizYah/basicNsFrontTemplate/tree/master/partials) shows some subdirectories and a number of examples.  Many clauses that appear in multiple types of files are used.
 
# Helpers
The `helpers` directory should contain any helpers that you create.  Since `ns-flip` is written with typescript, your helpers should be in typescript as well, with a `.ts` extension.

See [this example](https://github.com/YizYah/basicNsFrontTemplate/tree/master/helpers) for some ideas.

# Context
Your partials are automatically passed a complete context that is derived from your template's configuration and values in an ns file.  

For instance, in this [sample config file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/config.yml) you can find a list of `dataFunctionTypes` that refer to an earlier list of `componentTypes`.  When an ns file (see the [sample ns file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/sample.ns.yml)) for the template uses a dataFunctionType, `ns-flip` loads into context an object `boilerPlateInfo` that includes `componentType` for any given file.  

So your partials can refer to `boilerPlateInfo.componentType`.  For an example, see the next section ([Conditional Branching](#conditional-branching)).

As with all Handlebars helpers, you must explicitly specify their parameters and they do not have access to the full `ns-flip` context.

# Conditional Branching
`ns-flip` provides the full use of the [just-handlebars-helpers](https://www.npmjs.com/package/just-handlebars-helpers) package for the sake of basic conditions. For instance, that permits you to check a value in your context and conditionally branch.  

Here is an [example of conditional branching from context](https://github.com/YizYah/basicNsFrontTemplate/blob/master/partials/BUTTON_SECTION.hbs).  One element of the context is `boilerPlateInfo`, which contains a key `componentType`.  There is some basic branching here based on that value.  Another key of `boilerPlateInfo` is `nodeType`, which is used in an embedded branch.
