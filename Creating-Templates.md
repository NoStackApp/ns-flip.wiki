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
   ORIGINAL=~/projects/coolApp
   SAMPLE=$SAMPLES/sample
   cp -r $ORIGINAL $SAMPLES/sample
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

# Create Setup Sequence
Follow the instructions to [create your own _placeholder_ code generator](Placeholder-Code-Creation), analogous to `create-react-app` for React.

In short, find a $SAMPLE code base from which you would like to template.  Soon your $TEMPLATE will be generating a $STARTER and sample $CODE.

<a name="decide-needed-files"></a>

# Add Files
Follow the instructions to [add your needed files](Add-Needed-Files) by comparing `$SAMPLE` to `$CODE`.

# Create a Readme File
Although it's not technically required, in practice you will have to [create a README file](README-File) to make it clear how to use the template.  It is reasonable to assume that someone using your template doesn't know much at all about how to create the code themselves, so you have to hold their hand. 

# Support
Please [ask for help from our new community](https://spectrum.chat/ns-flip/support?tab=posts) or feel free to [open an issue](https://github.com/NoStackApp/ns-flip/issues/new).

Also, please contact us at `info@nostack.net` if you have suggestions or want us to see what you've created--could be we'll promote some examples soon. ☺ 
