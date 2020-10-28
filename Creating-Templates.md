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

6. Edit $TEMPLATE/sample.ns.yml and insert the following, replacing appropriately the contents between the less than and greater than signs:
    ```
    userClass: user
    codeName: MyApp
    template:
      dir: <$TEMPLATE>
      name: <Template name>
      version: 1.0
    ```

# Setup Code Sequence
Follow the instructions to [create your own _placeholder_ code generator](Placeholder-Code-Creation), analogous to `create-react-app` for React.

The whole thing is controlled by `placeholderAppCreation` in `$TEMPLATE/config.yml`.

<a name="decide-needed-files"></a>
# Identify Needed Files
Follow the instructions to [find your needed files](Find-Needed-Files) by comparing `$SAMPLE` to `$STARTER`.

# Add Files
1. Follow the instructions in [Build the Standard Directory](Standard-Directory) with all of standard files.

2. Follow the instructions in [Create Static Data Types](Static-Data-Types) with the static files and then [Dynamic File Partials](Dynamic-Files).

3. [Make the files customizable](Making-Files-Customizable).  That includes every `.hbs` file that you have created.

4. Create a sample [ns file](NS-File) that would generate `$SAMPLE` from scratch.

5. Run `ns newstarter` and then `ns generate` to repreoduce `$SAMPLE`. Compare results against `$SAMPLE`. Ideally, you should have a version of `$SAMPLE` that works just as well.  

6. [Create a README file](README-File).
The rest of this page expands on some details from the above list.

# Support
That's it!  Please feel free to [open an issue](https://github.com/NoStackApp/ns-flip/issues/new) or [ask for help from our new community](https://spectrum.chat/ns-flip/support?tab=posts)

Also, please contact us at `info@nostack.net` if you have suggestions or want us to see what you've created--could be we'll promote some examples soon. ☺ 

And .
