NS Files
--------
The ns file provides meta data that is used to generate a code base.  Your template contains a sample `ns.yml` file that should already exist from the beginning in your `meta` directory.  You can think of it as a config file.

# Settings in the `ns` File
The following items can appear there:

1. appName: change it to any string you'd like.  Of course, what you are creating may not really be an "app", but that's the most common case.
2. userClass: if your code is going to be for an application, you must specify a user class.  That's especially important when you are creating multiple applications for different user clases that will all share the same server.
3. template: various information about the template you used.  That should have been set automatically by `ns-flip` when you called `ns newcode`.
4. starter: the directory of the starter that you used.   That is also set automatically, but if you decide to use a new starter (to update your code base after changing or updating your template) then you should manually change the value of starter and then call `ns generate`.
5. backend: this key is reserved for various information relevant for code that connects to specific types of servers. Specific examples are described by your template and should be shown in an example.
6. inputs: this entry should also be filled out as specified in the instructions for your template.  The essential function of `inputs` is for information used by template code (specifically handlebars helper functions) to generate your code properly.
7. units: 
units:
  list:
    userClass: user
    slug: List
    highestComponent: Item
    hierarchy:
      constrain#user:
        create#item: null
inputs:
  highestUnits:
    - list



ns stands for [No Stack](https://www.nostack.net/), a company dedicated to the philosophy that good code is minimal in scope but leverages experts to maintain the rest.  The `ns.yml` file is the glue that specifies what you need in your stack.  The template may or may not use back end engines, but 

# Data Type Hierarchies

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
