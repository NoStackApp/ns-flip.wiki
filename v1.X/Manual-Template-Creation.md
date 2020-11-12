---
**_WARNING_** This is Version 1.X documentation.  Please see the [latest version documentation](https://ns-flip.nostack.net/)!
---

These are the steps performed by `ns newtemplate`. You can do them manually if you prefer.

1. Set up a few recommended directories to simplify things:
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
