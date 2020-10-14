Customizing Generated Code
--------------------
If you have a code base generated from `ns-flip`, you don't need to know much about `ns-flip`.

# Getting Started
Install ns-flip globally:
```
$ npm install -g ns-flip
```
Then please read the [rules](Safe-Custom-Code) for being certain that your code will be properly preserved.

# Safe Custom Code
You can change anything in generated code, but if you don't follow these rules for [safe custom code](Safe-Custom-Code), some changes will disappear.  When `ns generate` is called, `ns-flip` saves all of your changes, generates the code again, and then restores your changes to the proper locations. Any code not properly designated will be lost.

Actually, there's a `<code path>.backup` directory created when you generate.  So if you accidentally generated without properly testing your changes, you can always retrieve them from there.  But fair warning: every generation wipes out the last backup and creates a new one in its place.

# Using `ns test`

Fortunately, there's a quick sanity check built into the system.  To get started, 

Then you can test your code for compatibility with the rules for custom code whenever you'd like:
```
$ ns test -c <code directory>
```
It is advised to run `ns test` regularly.

## Understanding Test Results
If you did not pass the test because of "discrepancies", that means that you have custom code in the wrong locations.  Essentially, the `test` command regenerates your code into the directory `<codeDir>.test`, then compares the contents to your current `<codeDir>`.  There's a `diffs` file in `<codeDir>.test/diffs` showing any discrepancies.  If you understand what's happening, the solutions are usually straightforward, but it may seem confusing at first. 

You may want to learn the basics of `diff` outputs if you haven't already.

The problems (and their likely causes and solutions) are shown below.  They can be one of the following:
1. There are lines in the generated test code that do not appear in yours.  That would indicate that you removed some code, or that something in the version of your ns-flip is more uptodate than the version used to generate your code.  The solution is to add those lines to your code in the line number indicated, and then to try the test again.
2. Your code has lines not in the generated code.  That usually indicates that you added code in places not permitted in the code.  You need to insert all of your custom code in ns-custom areas, or to replace a section of the generated code using the "replacement" delimiter.  It's always preferred to place code into a custom area rather than replacing, but if you must then replacement works.  
3. Your code is simply different.  That situation can arise from one of two situations:

     (a) You may simply need to lint your code and remove linting errors.  For instance, it could be that your code using a double quote and the generated code uses a single quote. 

     (b) Your code may have missing or altered comment lines for delimiting sections or custom code areas. You may have to look at the generated code a bit to identify the discrepancies.

4. Your code has files that don't appear in the generated code.  You need to move them to the `src/custom` directory.
5. The generated code has files that don't appear in your code.  That normally means that you deleted a generated file.  Technically, that doesn't pose an immediate problem, given that in the worst case a future regeneration of code will add a file.  But the deletion won't last.  Probably there's a better solution by replacement of sections, possibly incorporating code or components programmed within the [custom directory](Safe-Custom-Code#custom-files).
