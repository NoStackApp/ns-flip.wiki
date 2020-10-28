Here are the steps to create a template:

![steps](images/create-template-steps.png)

Below we refer to a [sample template](https://github.com/YizYah/basicNsFrontTemplate).

# Create New Template
1. Install the cli:
    ```console
    npm i -g ns-flip
    ```
   Alternatively, run `npx ns-flip` instead of `ns` when calling commands.
   
2. set up a few recommended directories to simplify things:
    ```console
    NS_DIR=~/ns
    TEMPLATES=$NS_DIR/templates
    STARTERS=$NS_DIR/starters
    SAMPLES=$NS_DIR/samples

    mkdir $NS_DIR
    mkdir $TEMPLATES
    mkdir $STARTERS
    mkdir $SAMPLES
    ```
3. identify a sample code base to serve as a model for your template.
    ```console
   
    ORIGINAL_SAMPLE=~/projects/coolApp
   cp -r $ORIGINAL_SAMPLE $SAMPLES/coolApp
   SAMPLE=$SAMPLES/coolApp
    ```
   You could actually use the original sample, but making a copy will let you play around with the contents, which will make it easier to confirm that your template is producing the right results.
    
    <a name="createTemplateDir"></a>
4. Create a `$TEMPLATE` directory:
    ```console
   TEMPLATE=~/ns/templates/ns-template-<description>
   mkdir $TEMPLATE
    ``` 
    We are recommending that you call the file `ns-template-<description>`, so that if you decide to release it on `npm` it will be easy for people who want to use `ns-flip` templates to find.

    Then create the [basic directories](Basic-Folder-Structure).  

    <a name="edit-config-file"></a>
5. [Edit your config file](Config-File) `$TEMPLATE/config.yml` to contain basic template info and the `dirs`.

# Setup Code Sequence
Follow the instructions to [create your own _placeholder_ code generator](Placeholder-Code-Creation), analogous to `create-react-app` for React.

# Decide Needed Files
Now it's time to figure out how to add the proper files.  

Remember that our goal is that you can completely regenerate `$SAMPLE` with your template.  So in short, you have to figure out the differences between $SAMPLE and $STARTER, then classify them into types of files.

1. `diff` the directories $SAMPLE and $STARTER (excluding certain directories like `node_modules`) to find all of the missing files to add.

    Here's an example diff call that sorts the results and sends them to a file.  Some `sed` commands then make the file more readable.  
    
    Note that there are some `exclude` statements added.  Depending on what you've got, you might change those or consider whether others are also worth adding.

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
   
   You may have a number of differences that are only due to a different name or something.  Those you can just ignore.  You also should expect to see a `$STARTER/meta` directory that does not exist in your sample app.  

   You may realize that you have to run additional setup commands (e.g. `git init $appDir`).

   You may need to modify the diff command to add extra excusions e.g. `--exclude=.git`. 
    
   The only important thing is to note any new files in `$SAMPLE` and files that are changed.

    Here's a very short example:
   
    ```
    Only in /home/fred/ns/starters/latest/: meta
    Only in /home/fred/ns/samples/latest/src/commands: push.ts
    Only in /home/fred/ns/samples/latest/src: pushChanges.ts
    ```

    <a name="classify-files"></a>
2. from the list of new or changed files, [classify each file](Classifying-Files) as standard, custom static or custom dynamic, or not related to the template.

    In the above example, `src` has `pushChanges.ts` and `commands/push.ts`.  If a file is just an application-specific command, like `pushChanges`, it will probably have to be placed into a `custom` directory, and is not directly relevant to the creation of the template.
    
3. The simplest thing to do may be to create a `custom` directory in `$SAMPLE` and then refactor over to there the purely business logic files.  Then you can add an `--exclude=custom` to your `diff` and call it again.

# Add Files
1. Follow the instructions in [Build the Standard Directory](Standard-Directory) with all of standard files.

2. Follow the instructions in [Create Static Data Types](Static-Data-Types) with the static files and then [Dynamic File Partials](Dynamic-Files).

3. [Make the files customizable](Making-Files-Customizable).  That includes every `.hbs` file that you have created.

4. Create a sample [ns file](NS-File) that would generate `$SAMPLE` from scratch.

5. Run `ns newstarter` and then `ns generate` to repreoduce `$SAMPLE`. Compare results against `$SAMPLE`. Ideally, you should have a version of `$SAMPLE` that works just as well.  

6. [Create a README file](README-File).
The rest of this page expands on some details from the above list.

# Support
That's it!  Please contact us at `info@nostack.net` if you have suggestions or want us to see what you've created--could be we'll promote some examples soon. ☺ 

And please feel free to [open an issue](https://github.com/NoStackApp/ns-flip/issues/new) or [ask for help from our new community](https://spectrum.chat/ns-flip/support?tab=posts).
