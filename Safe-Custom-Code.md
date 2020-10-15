Safe Custom Code
------------------------
Your changes need to follow the guidelines below to be preserved even after a regeneration.  If you have a problem with doing so, please contact us at info@pivotate.com with any issues or requests.
 

The following types of changes are preserved:
1. Code in Designated Custom Locations
2. Replacement of Designated Sections
3. Files in a designated custom folder


# Custom Added Code
You may insert any code that your app requires within *pre-designated* locations.  Please note that you cannot add one yourself that wasn't generated from the template!  A custom code location is currently specified with commented out delimiters at the beginning and end, as follows:

```
// ns__custom_start unit: <unit name> comp: <component  name> loc: <location name>
…  custom code inserted here…
// ns__custom_end unit: <unit name> comp: <component  name> loc: <location name>
```

That code should be replaced completely after a generation, and is ideal.  If you feel a need to add custom code somewhere else in a file, contact your template maintainer and explain why you think that a custom section should be designated in the precise file and location.

Please understand that code outside of the custom locations will **not persevere** through a regeneration of the code.

# Replacement Code
The files contain several sections which can be replaced by your own code.  They are currently designated as follows:

```
// ns__start_section <location name>
…  replaceable here…
// ns__end_section <location name>
```

Please note that, even though your replacement will be preserved, that doesn't mean that the code might be broken.  For instance, if in the future the ns file changes and there's a different hierarchy in a unit, a query might change as well on the back end, breaking your replaced code.   So it’s always preferred to used custom code sections rather than to replacement code.  And in general, it's better to replace a subsection than a larger section.  But, often replacement code will be necessary somewhere in a code base. To replace a section, change the commented out delimiters as follows, and then your changes to the code within will persist:

```
// ns__start_replacement <location name>
…  replaceable here…
// ns__end_replacement <location name>
```

Note that removing code is also possible, by simply creating an empty replacement section:
```
// ns__start_replacement <location name>
// ns__end_replacement <location name>
```


# Custom Files

There is a designated folder, usually `src/custom`, for your own code.  You can do whatever you’d like there.  Just realize that the more you change from generated code the more fragile the changes will be, so the general rule is that it’s better to stick to the generated components if you can.

