Here are the steps to create a template:

![steps](images/create-template-steps.png)

Below we refer to a [sample template](https://github.com/YizYah/basicNsFrontTemplate).

# Create New Template
1. Install the cli:
    ```console
    npm i -g ns-flip
    ```
   Alternatively, run `npx ns-flip` instead of `ns` when calling commands.
   
2. call
    ```console
    ns newtemplate
    ``` 
    and answer the questions there.  If you want to see what the command did, you can also see how to [do it manually]().
    
# Create Setup Sequence
Follow the instructions to [create your own _placeholder_ code generator](Setup-Sequence), analogous to `create-react-app` for React.

In short, find a `$SAMPLE` code base from which you would like to template.  Soon `$TEMPLATE` will be generating a `$STARTER` and from it sample `$CODE`.

<a name="decide-needed-files"></a>

# Add Files
Follow the instructions to [add your needed files](Add-Needed-Files).  You keep calling `diff` on `$SAMPLE` and `$CODE` and making them more and more equivalent until you have a version of the working code that was produced by the template.

# Create a Readme File
Although it's not technically required, in practice a [README file](README-File) is necessary to explain how to use the template.  Actually, `ns newtemplate` generated a stub for you. 

# Support
Please [ask for help from our new community](https://spectrum.chat/ns-flip/support?tab=posts) or feel free to [open an issue](https://github.com/NoStackApp/ns-flip/issues/new).

Also, please contact us at `info@nostack.net` if you have suggestions or want us to see what you've created--could be we'll promote some examples soon. ☺ 
