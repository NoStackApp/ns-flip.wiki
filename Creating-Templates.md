Here are the steps to create a template:

![steps](images/create-template-steps.png)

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
    and answer the questions there..
    
    
<a href="http://www.youtube.com/watch?feature=player_embedded&v=_Wg1J9KKvns
" target="_blank"><img src="http://img.youtube.com/vi/_Wg1J9KKvns/0.jpg" 
alt="Get Started Templating ns-flip 1.6" width="240" height="180" border="10" /></a>


# Create Setup Sequence
Follow the instructions to [create your own setup sequence](Setup-Sequence).

In short, when you called `ns newtemplate` you identified a `$SAMPLE` code base from which you would like to template.  Soon `$TEMPLATE` will be generating a `$STARTER` and from it sample `$CODE` that runs any third party clis you used and adds other needed packages. 

It's effectively like a placeholder generator, analogous to `create-react-app` for React.

<a name="decide-needed-files"></a>

# Add Files
Follow the instructions to [add your needed files](Add-Files-For-Customization).  You keep calling `diff` on `$SAMPLE` and `$CODE` and making them more and more equivalent until you have a version of the working code that was produced by the template.

# Create a Readme File
Although it's not technically required, in practice a [README file](README-File) is necessary to explain how to use the template.  Actually, `ns newtemplate` generated a stub for you. 

# Support
Please [ask for help from our new community](https://spectrum.chat/ns-flip/support?tab=posts) or feel free to [open an issue](https://github.com/NoStackApp/ns-flip/issues/new).

Also, please contact us at `info@nostack.net` if you have suggestions or want us to see what you've created--could be we'll promote some examples soon. ☺ 
