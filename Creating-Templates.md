Here are the steps to create a template:

![steps](images/create-template-steps.png)

Below we refer to a [sample template](https://github.com/YizYah/basicNsFrontTemplate).

# Create New Template
1. Install the cli:
    ```
    npm i -g ns-flip
    ```
   Alternatively, run `npx ns-flip` instead of `ns` when calling commands.
   
2. set up a few recommended directories to simplify things:
    ```console
    mkdir ~/ns
    mkdir ~/ns/templates
    mkdir ~/ns/starters
   TEMPLATES=~/ns/templates
   STARTERS=~/ns/starters
    ```
3. identify a sample code base to serve as a model for your template.
    ```console
    SAMPLE=~/projects/latest
    ```
    
    <a name="createTemplateDir"></a>
4. Create a `$TEMPLATE` directory:
    ```console
   TEMPLATE=~/ns/templates/ns-template-<description>
   mkdir $TEMPLATE
    ``` 
    We are recommending that you call the file `ns-template-<description>`, so that if you decide to release it on `npm` it will be easy for people who want to use `ns-flip` templates to find.

    Then create the [basic directories](Basic-Folder-Structure).  

    <a name="editConfigFile"></a>
    
5. Edit your config file `$TEMPLATE/config.yml`.  Add the following, substituting as appropriate between the less than and greater than signs:
     ```
    name: <Template Name>
    version: 1.0
    category: <Description>
    ```
   For `category`, currently you can put whatever you'd like to describe it.  You could probably put the name of a common Framework if it's relevant.  
   
   The category may be used soon for classification in a registry of shared templates.  In theory, is should be possible to switch between templates of a shared type that meet criteria. You may also create switchable templates yourself, which will allow you to switch between various looks or other options.
   
    
# Specify a Setup Code Sequence
1. Follow the instructions to [create your own _placeholder_ code generator](Placeholder-App-Creation), analogous to `create-react-app` for React.

IL
9+
2. Generate a starter to confirm that your setup code is generating a code base.
    ```
    STARTER=$STARTERS/temp
    ns newstarter -t $TEMPLATE -s $STARTER
    ```
    You should see this:
    ```
    ? ns newstarter -t $TEMPLATE -s $STARTER
      ✔ Create Starter Directory
      ✔ Execute Pre-Commands
      ✔ Install General Packages...
      ✔ Install Dev Packages...
      ✔ Add Meta-Data
    ```
    
    Make sure that everything looks about right.

# Decide Needed Files
Now it's time to put in specific files.
1. `diff` the directories $SAMPLE and $STARTER (excluding `node_modules`) to find all of the missing files to add:
    ```
    diff -qr --exclude=node_modules $SAMPLE/ $STARTER/
    ```
    You may have a number of differences that are only due to a different name or something.  Those you can just ignore.  You also should expect to see a `$STARTER/meta` directory that does not exist in your sample app.  
    
    The only important thing is to note any new files in `$SAMPLE` and files that are changed.

    Here's a very short example:
    ```
    Only in /home/fred/ns/starters/latest/: meta
    Only in /home/fred/ns/samples/latest/src/commands: push.ts
    Only in /home/fred/ns/samples/latest/src: pushChanges.ts
    ```

2. from the list of new or changed files, [classify each file](Classifying-Files) as standard, custom static or custom dynamic, or not related to the template.

    In the above example, `src` has `pushChanges.ts` and `commands/push.ts`.  If a file is just an application-specific command, like `pushChanges`, it will probably have to be placed into a `custom` directory, and is not directly relevant to the creation of the template.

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
