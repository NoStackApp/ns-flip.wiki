If you have a code base generated from `ns-flip`, you don't need to know much about the tool to modify the code.  You really only need to run the one command `test`, and to understand how to make safe updates.

To modify a code base:

![steps](images/custom-code-steps.png)

# Set Up
1. Get your code base and _starter_ from the maintainer if it isn't you. e.g.
    ```
    PROJECT_NAME=multitask
    mkdir ~/ns
    STARTERS=~/ns/starters
    mkdir STARTERS
    STARTER=$STARTERS/basicStarter   
    mkdir $STARTER
    # copy contents of the starter into $STARTER

    mkdir ~/projects
    CODE=~/projects/$PROJECT_NAME
    mkdir $BASE   
    ``` 

    _Note_: the starter was derived from a template, and you will need it to test your custom code. 

2. If necessary, modify the path of the starter in your "ns file" (`$CODE/meta/ns.yml)`.  You should see the directory specified in that file (`starter: <starter dir>`).  If the path `<starter dir>` is wrong, update it to `$STARTER`.

    **_Note_**: We recommend using the convention of creating a `~/ns` directory with the subdirectories `starters` and `templates` to simplify things.  Doing so would remove the need for this step.

3. Make sure this test passes:
    ```
    $ npx ns-flip test -c $CODE
    ```
    If it fails, contact the code base maintainer.  It probably means that either: (1) you have the wrong starter, or (2) they didn't give you an up-to-date generation of the code base.

# Modify Code
Please read the [rules for custom code](Safe-Custom-Code).

Then start coding, running `npx ns-flip test -c $CODE` regularly.  If the test fails, see [Understanding Test Results](Understanding-Test-Results) for an explanation.

# Support
If you have any problems, please feel free to [ask for help on our community](https://spectrum.chat/ns-flip/support?tab=posts).
