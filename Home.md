The [ns-flip](https://github.com/NoStackApp/ns-flip) CLI supports applying templates to the same code base multiple times without losing custom changes.  That divides up code maintenance.  A devhttps://github.com/NoStackApp/ns-flip/wiki/eloper of a site can focus entirely on custom content and a template maintainer can handle the large architecting and package updates.

# Uses
There are a few use cases for this.  Perhaps you want to...
* promote a particular framework or tool with templates.
* regularly create very similar code bases.  For instance, an app developer.  This makes new creation faster and maintenance simpler.
* have others to modify and update your code.  If you use an updatable template, you reduce considerably the level of training needed by a person to modify legacy code.  Rather than having to hire someone capable of architecting it, you can hire a basic developer at a fraction of the cost.  They will have to understand much less, and they can do a lot less damage, because their code is limited to designated custom locations.

# Documentation
From these use cases, we see three roles, each with their own documentation:
1. [Adding Custom Code](Creating-Custom-Code)
2. [Building a Code Base](https://github.com/NoStackApp/ns-flip/wiki/Building-Code-Bases)
3. [Creating Templates](https://github.com/NoStackApp/ns-flip/wiki/Creating-Templates)