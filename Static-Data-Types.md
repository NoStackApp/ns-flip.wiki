If your sample you are templating has a type of file that you want to allow your users to specify statically, do the following:

1. Copy a sample instance of the type of file needed from $SAMPLE to the `static` file.  Rename it with a name for the abstracted type and give it a `.hbs` suffix.  For instance, if `$SAMPLE/src/commands/push.ts`) could be called a `command`, then you could create a `$TEMPLATE/static/command.hbs` file from it.

    You then can modify it by adding any partials or helpers that you'd like.
    
2. Add the name under `static` to the config file.  Here's one for a file named `command.hbs`:
    ```
    static:
      command:
        suffix: '.ts'
    ```  
3. Make sure you've got a `static` directory in `dirs` e.g.:
    ```
    dirs:
      static: src/static
    ``` 
4. You can modify the handlebars file to make it customizable, and also use any of the `ns-flip` context that you need to generate the file correctly, e.g. the name.  You can also take advantage of a completely flexible `specs` section that can be set in an 
