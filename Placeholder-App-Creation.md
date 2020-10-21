`ns-flip` lets you create a "placeholder" builder for whatever type of app you are templating.  You can think of it as the equivalent of what `create-react-app` is for a React application. So if you want the world to use a certain type of app, you can make a placeholder version quickly with `ns-flip`.  

To do this, take a `$SAMPLE` and come up with a list of programs that you executed and packages you installed to create $SAMPLE.  (If you are using a $SAMPLE that you didn't create, and you don't know whether they called any special tools, you'll just have to add the packages.)

# Specification
You can place in your config file a `placeholderAppCreation` object, which executes a sequence of commands.  See the [config file for the sample template](https://github.com/YizYah/basicNsFrontTemplate/blob/master/config.yml).

There are three keys under `placeholderAppCreation`:
1. **`preCommands`** These get executed automatically in the order that you place them. 
    * A `title` will show up when your template user watches the progress from the command prompt. 
    * `file` is the name of the command or bash script that you want to execute.  (Note: `npx` is used in the sample because it's better to get the latest version of a tool just in that session.)  
    * `arguments` is of course the list of arguments passed into the command.
    
    Note that you could create a bash script, stored in your template directory, to execute.  So you have the ability to add whatever sequence you like.
    
2. **`mainInstallation`** This is an array of packages that get installed by `npm`. See the [sample config file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/config.yml). 
3. **`devInstallation`** An array of packages that get installed by `npm` for dev.

# Leaving Versions Dynamic
A big goal of `ns-flip` is to let you have the latest of everything in your stack, so we encourage this approach rather than providing a hardcoded `package.json` file. On the debit side, you need to be sure to update any code if conflicts arise with the latest versions of packages used.

If need be, you can of course hardcode the version of a package listed in `mainInstallation` or 
`devInstallation`, e.g. `'@apollo/react-hoc@3.1.5'` in the [config file for the sample template](https://github.com/YizYah/basicNsFrontTemplate/blob/master/config.yml).
