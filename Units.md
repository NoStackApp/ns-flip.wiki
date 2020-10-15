You can ignore this section altogether if your template does not support dynamic data.  (Or if your own code base does not use that capability.)  But if you expect to use queries, you will probably need to add at least one unit to your ns file. 

# Intro
An `ns.yml` for an app contains the `units` section.

A unit is a building block for a dynamic UI.  It's typically a query to the back end.  Each unit contains:
* a `hierarchy` of data types, where each data type appears only once.
* possibly other key values used by specific templates.

Here's a typical unit specification in the `ns.yml` file:
```
  products:
    slug: Products
    highestComponent: Product
    hierarchy:
      constrain#seller:
          create#product:
              create#spec:by 
                  create#details: null
              create#location: null
```

# Hierarchy
The hierarchy is a simple yaml hierarchy where each key is a data type string.

Each data type string contains a prefix followed by a pound sign and the name of the type.  The prefix is the [data function type](#data-function-types).

## Data Types
Each hierarchy is created from data types.  The value for each type is it's children, or `null` if it has no children.  So for instance, in this case a `seller` has `products`, which have `specs` that have `details`.  In addition, `products` have `locations` where they are sold. 

## Data Function Types
The data function types tell what is to be done with the data type in the given unit.  For instance, "create" might mean that the user has the right to create one. For instance, a `product` can be created for a `seller` in this case. A common data function type is "constrain".  That means that the type is used to constrain the query, rather than showing up in the returned data.  In this case, the `seller` is constraining the data returned, so that data will only show for a given selected seller.

Each data function type is defined by the template.  Your template should contain a list of data function types that you can use. The template specifies types of files generated for each, and contains specific file templates that are used to generate them when you call `ns generate -c $CODE`. 

# Template Specific Key Values.

A `slug` may be used in some templates, for instance to create a filename.  The `highestComponent` also may be needed.  The README of your template should tell you in such a case.


An important constraint is that in a given unit's hierarchy each data type appears **only once**.  

You can, of course, start simple and build Creating a them up.  Any time you like, you can call `ns generate` and it will modify the code that you have so far to include changes to your units and their hierarchies.

# Building a Hierarchy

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
Look in the `README` file of your template for information about the types of elements used.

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

# Data Types
Note that nothing is stated in the hierarchy about data type.  By default, everything is a string.  Other types may be supported by specific templates and by various frameworks.  For instance, the NoStack backend currently supports strings, numbers, booleans and sets.

By default, everything is a string.  When you want to generate a backend as well, you need to provide more information. A template may also support multiple data types.

To start, you can try producing something with just strings.  In addition to the required `hierarchy`, a unit specification may also include a `properties` section that specifies various properties for data types.  For instance, the following exerpt from an `ns.yml` file shows that for the type `done` the data type is `boolean`.
```
    properties:
        done:
            dataType: boolean
```

# Joins 
More complex interfaces can be built with joining units, which provides complete querying expressive power if the template is used for connecting to an actual backend.

[More documentation about Joins is planned.]