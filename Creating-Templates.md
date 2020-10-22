It may take a bit of effort to generate your first template, but once you get the hang of it you can do it fairly quickly. If you have trouble, try [reaching out for help](https://spectrum.chat/ns-flip/support?tab=posts) in our new community.

# What You'll Have to Know
  1. the basics of the templating language [Handlebars](https://handlebarsjs.com/guide/).  (It's a very simple language to learn.)  Check out [Handlebars in `ns-flip`](Handlebars-in-ns-flip) for how to use it in a template.

  2. the ns [rules for safe custom code](Safe-Custom-Code) so that you will understand how to mark up your template files.

  3. how to create a [ns file](NS-File) and use an ns template so that you can create your sample ns file.

# Steps to Create a Template
Here's a recommended approach to create your first template. We plan to provide a command soon for `ns-flip` to prompt you through the process. 

Below we refer to a [sample template](https://github.com/YizYah/basicNsFrontTemplate).

1. Install the cli:
    ```
    npm i -g ns-flip
    ```
2. set up a few directories to simplify following these instructions:
    ```
    mkdir ~/ns
    mkdir ~/ns/templates
    mkdir ~/ns/starters
    ```
3. find a sample code base to serve as a model for your template.  We will call its directory `$SAMPLE` e.g. `SAMPLE=~/projects/latest`.

4. Define $TEMPLATE e.g. `TEMPLATE=~/ns/templates/ns-template-oclifMulti` and then [create the basic directories](Basic-Folder-Structure).  We are recommending that you call the file `ns-template-<description>`, so that if you decide to release it on `npm` it will be easy to find.

5. Edit your config file `$TEMPLATE/config.yml`.  Add the following, substituting texts as appropriate between less than and greater than signs:
     ```
    codeName: <SampleName>
    
    template:
      dir: <$TEMPLATE>
      name: <TemplateName>
      version: 1.0
    
    ```
6. Follow the instructions in [Placeholder App Creation](Placeholder-App-Creation). 

7. define a directory (not yet created) `$STARTER` e.g. `STARTER=~/ns/starters/latest`, and then run `ns newstarter -t $TEMPLATE -s $STARTER` and confirm that you are generating into $CODE into $STARTER.  You should get this:
    ```
    ? ns newstarter -t $TEMPLATE -s $STARTER
      ✔ Create Starter Directory
      ✔ Execute Pre-Commands
      ✔ Install General Packages...
      ✔ Install Dev Packages...
      ✔ Add Meta-Data
    ```
8. `diff` the directories $SAMPLE and $STARTER (excluding `node_modules`) to find all of the missing files to add:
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

9. from the list of new or changed files, [classify each file](Classifying-Files) as standard, custom static or custom dynamic, or not related to the template.

    In the above example, `src` has `pushChanges.ts` and `commands/push.ts`.  If a file is just an application-specific command, like `pushChanges`, it will probably have to be placed into a `custom` directory, and is not directly relevant to the creation of the template.

10. Follow the instructions in [Build the Standard Directory](Standard-Directory) with all of standard files.

11. Follow the instructions in [Create Static Data Types](Static-Data-Types) with the static files and then [Dynamic File Partials](Dynamic-Files).

13. [Make the files customizable](Making-Files-Customizable).  That includes every `.hbs` file that you have created.

14. Create a sample [ns file](NS-File) that would generate `$SAMPLE` from scratch.

15. Run `ns newstarter` and then `ns generate` to repreoduce `$SAMPLE`. Compare results against `$SAMPLE`. Ideally, you should have a version of `$SAMPLE` that works just as well.  

16. [Create a README file](README-File).
The rest of this page expands on some details from the above list.

That's it!  Please contact us at `info@nostack.net` if you have suggestions or want us to see what you've created--could be we'll promote some examples soon. ☺ 

And please feel free to [open an issue](https://github.com/NoStackApp/ns-flip/issues/new) or [ask for help on our community](https://spectrum.chat/ns-flip/support?tab=posts).
