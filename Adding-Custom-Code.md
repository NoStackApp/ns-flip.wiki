If you have a code base generated from `ns-flip`, you don't need to know much about the tool to use it.  You really only need to run the command `ns test`.

# Getting Started
Install ns-flip globally:
```
$ npm install -g ns-flip
```

You also will need to get two things from whoever built your code base:
1. the code base itself.  We'll refer to that directory as `<code>`.
2. the `starter` that they used.  We'll refer to that directory as `<starter>`.  You'll need that for running `ns-test` discussed below.

Finally, you will have to be sure that the path of the starter is set correctly in your "ns file" (`<code>/meta/ns.yml)`.  You should see the directory as line in that file (`starter: <starter>`).

Then, you can start coding.  But please read the [rules for custom code](Safe-Custom-Code) first.

# Safe Custom Code
You can change anything in generated code, and it will run properly, so you may think everything is fine.  The problem is that if you don't follow the rules for [safe custom code](Safe-Custom-Code), your changes will likely disappear when the code gets regenerated.  When `ns generate` is called, `ns-flip` records all of your changes, generates the code from scratch, and then reapplies your changes in their proper locations. So any modifications to the code not done correctly will be lost!

Actually, there's a temporary backup directory created when you generate.  Say that your code is in the directory `<code>`.  After running `ns generate -c <code>`, a backup will be created at `<code>.backup`.  So if you accidentally generated without properly testing and correcting your changes, you can retrieve everything from there.  But fair warning: every call to `ns generate -c <code>` wipes out the last backup and creates a new one in its place.

# Using `ns test`

Fortunately, there's a quick sanity check built into the system: you can test your code to see whether your modifications are safe by running:

```
$ ns test -c <code>
```
It is advised to run `ns test` regularly.

## Understanding Test Results
If you did not pass the test because of "discrepancies", that means that you have custom code in the wrong locations.  Essentially, the `test` command regenerates your code into the directory `<code>.test`, then compares the contents to your current `<code>`.  There's a `diffs` file in `<code>.test/diffs` showing any discrepancies.  If you understand what's happening, the solutions to reported discrepancies are usually straightforward.  But it may seem confusing at first. 

If you haven't worked with diff, you may want to [learn the basics](https://ss64.com/bash/diff.html).

### Using Current Code
Please note that it your code base must be current, or `ns test` will not work properly.  By a current code base, we mean that `ns generate` was last run with the same `<starter>` and ns file that you have.  

Any time the ns file (`<code>/meta/ns.yml`) changes or the contents of your `<starter>` change, you should run `ns generate -c <code>`.   If you don't know what that means, ask the person who built your code base, or check out [building code bases](Building-Code-Bases).  You might also be sure that you and the one who built your code base are both using the latest version of `ns-flip`, in the unlikely event that there were any breaking changes.

### Types of Discrepancies
Types of reported discrepancies (and their likely causes and solutions) are shown below.
1. Your code has files that don't appear in the generated code.  You need to move them to the [custom directory](Safe-Custom-Code#custom-files).
2. The generated code has files that don't appear in your code. The most likely reason is that someone deleted some files. The solution is just to add them back from the `<code>.test` directory. 
3. Lines in the generated test code do not appear in yours.  That would indicate that you removed some code.  The solution is to add those lines to your code in the line number indicated, and then to try the test again. To remove code properly, you need to replace an entire designated section with an empty version, as explained in [Replacement Code](Safe-Custom-Code#replacement-code).  If no appropriate section exists, you may have to replace a larger section.  You probably should also contact the template maintainer and suggest adding a new section if you think that the removal would be needed in a number of code bases.
4. Your code has lines not in the generated code.  That usually indicates that you added code in places not permitted in the code.  You need to insert all of your custom code in ns-custom areas, or to replace a section of the generated code using the "replacement" delimiter.  It's always preferred to place code into a custom area rather than replacing, but if you must then replacement works.  
5. Your code is simply different.  That situation can arise from one of two situations:

     (a) You may simply need to lint your code and remove linting errors.  For instance, it could be that your code using a double quote and the generated code uses a single quote. 

     (b) Your code may have missing or altered comment lines for delimiting sections or custom code areas. You may have to look at the generated code a bit to identify the discrepancies.

5. The generated code has files that don't appear in your code.  That normally means that you deleted a generated file.  Technically, that doesn't pose an immediate problem, given that in the worst case a future regeneration of code will add a file.  But the deletion won't last.  Probably there's a better solution by replacement of sections, possibly incorporating code or components programmed within the [custom directory](Safe-Custom-Code#custom-files).
