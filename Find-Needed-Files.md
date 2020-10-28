If you are following the [steps to create a template](Creating-Templates#decide-needed-files), you should by now have defined `$SAMPLE` and `$STARTER` environmental variables.   

Remember that our goal is that you can completely regenerate `$SAMPLE` with your template.  So in short, you have to figure out the differences between $SAMPLE and $STARTER, then classify them into types of files.

Here are the basic steps:
1. Use `diff` to [identify differences](#using-diff)
2. [Remove irrelevant discrepancies](#removing-irrelevant-files-and-discrepancies).  Modify your config file and possible `$SAMPLE` until you can repeat the `diff` test and be left with nothing but files that belong in your template
3. [Classify](#classify-remaining-files) those remaining files as `standard`, `static` or `dynamic`.

Following is more detail for each step.

# Using diff
`diff` the directories `$SAMPLE` and `$STARTER` (excluding certain directories like `node_modules`) to find all missing files to add.

Here's an example diff call that sorts the results and sends them to a file.  Some `sed` commands then make the file more readable.  
    
Note that there are some `exclude` statements added.  Depending on your code base, you might change those statements or consider whether others are also worth adding.

```console
DIFFS_FILE=$NS_DIR/diffs
diff -qr --exclude=node_modules \
         --exclude=.git \
         --exclude=.idea  \
    $SAMPLE/ $STARTER/ \
    | sort > $DIFFS_FILE
sed -i "s|$SAMPLE|\$SAMPLE|g" $DIFFS_FILE
sed -i "s|$STARTER|\$STARTER|g" $DIFFS_FILE
sed -i "s|: |\/|g" $DIFFS_FILE
sed -i "s|Only in \$SAMPLE/|not being generated: |g" $DIFFS_FILE
sed -i "s|Only in \$STARTER/|new added: |g" $DIFFS_FILE
```
   
Here's a sample output:
```
Files $SAMPLE/.eslintrc and $STARTER/.eslintrc differ
Files $SAMPLE/package.json and $STARTER/package.json differ
Files $SAMPLE/package-lock.json and $STARTER/package-lock.json differ
Files $SAMPLE/README.md and $STARTER/README.md differ
not being generated: /lib
not being generated: /.nyc_output
not being generated: /oclif.manifest.json
not being generated: src/ask.ts
not being generated: src/commands/pull.ts
not being generated: src/commands/push.ts
not being generated: src/executeCommand.ts
not being generated: src/getProjects.ts
not being generated: src/pullCode.ts
not being generated: src/pushCode.ts
not being generated: src/types.ts
not being generated: test/commands/pull.test.ts
not being generated: test/commands/push.test.ts
new added: meta/customCode.json
new added: src/commands/hello.ts
new added: test/commands/hello.test.ts
```

# Removing Irrelevant Files and Discrepancies
You see in the above sample that:
 * a few files are ["new added"](#remove-new-added-file-diffs), meaning that they do not exist in `$SAMPLE`.
 * 4 files are [different](#differing-files)
 * several in $SAMPLE are [not yet being generated](#files-not-being-generated)

We will deal with each separately.
## Remove New Added File Diffs
These can be either necessary (such as `meta`, needed by any code base) or superfluous.  In the above case, it happens that `hello` is a test that is generated automatically by a tool that was used in the setup sequence.  

The second type of files should be removed.  That can be done with a call to `rm` in `placeholderAppCreation.preCommands` in the config file:

```
  preCommands:
    - title: setup git
      file: git
      arguments:
        - init
        - $appDir
    - title: remove extra hello file
      file: rm
      arguments:
        - $appDir/src/commands/hello.ts
    - title: remove extra hello test
      file: rm
      arguments:
        - $appDir/test/commands/hello.test.ts
```

An added file or directory that is necessary can simply be copied over to $SAMPLE:
```
cp -r $STARTER/meta/ $SAMPLE/meta
```

## Differing Files
The most important file to check for differences is the `package.json` if you've got one:
```console
diff $STARTER/package.json $SAMPLE/package.json
```

You need to be sure that any discrepancies in version or in packages are due to custom changes not relevant to the template.  For instance, if $SAMPLE contains a package that is not in $STARTER because the package was used for business logic relevant to the specific $SAMPLE code, then that's not relevant to the template.  On the other hand, if you added a package update that would be relevant to any user of the template, then you should add it to the config file.  For instance, say you get a discrepancy between the versions of mocha:
```
21c28
<     "mocha": "^5.0.2",
---
>     "mocha": "^7.1.2",
41c48
```
That's because you added that due to a security vulnerability with the older version.  So you can add or update `placeholderAppCreation.mainInstallation` to ensure that any starter will have the correct version.
```
  mainInstallation:
    - mocha@7.1.2
```  

You can also look at the results of `diff` on the other files and make sure that you know the reason.  Usually, it won't be an issue. Sometimes the difference is just due to something like using a different name than the sample, and can be ignored.  

## Files Not Being Generated
These files fall into a few categories:
* You must tell `ns-flip` to ignore them.  Ignored files do not change when you call `regenerate` and are ignored when you run `test`.

  Files in `.git`, `meta`, and the `custom` directories get ignored automatically by `ns-flip`.  Also 'package.json' and 'package-lock.json'.  Currently, any further files that should be ignored must be added into the config file as an array under `ignore`.  For instance:
    ```
    ignore:
      - lib
      - oclif.manifest.json
      - .nyc_output
    ```
* You may have files that are purely for business logic and that would never be generated by the template.  For instance, a file to define a function that is only relevant to $SAMPLE.

Create a `custom` directory in `$SAMPLE` (based on `dirs.custom` in the config file).  Then, refactor over to there the purely business logic files.  Then you can add an `--exclude=custom` to your `diff` and call it again.

* The remaining files not being generated should in fact be generated by the template, and must be classified.

    <a name="classify-files"></a>
# Classify Remaining Files
From the list of new or changed files, [classify each file](Classifying-Files) as standard, custom static or custom dynamic.

In the above example, `src` has `pushChanges.ts` and `commands/push.ts`.  If a file is just an application-specific command, like `pushChanges`, it will probably have to be placed into a `custom` directory, and is not directly relevant to the creation of the template.
    


If you are following the steps to create a template, please [return now](Creating-Templates#decide-needed-files).
