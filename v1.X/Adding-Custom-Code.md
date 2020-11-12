---
**_WARNING_** This is Version 1.X documentation.  Please see the [latest version documentation](https://ns-flip.nostack.net/)!
---

You don't have to know much about `ns-flip` to modify code generated with it.  You only need to understand how to make safe updates and test for them.

To modify a code base:

![steps](images/custom-code-steps.png)

# Set Up
1. If someone else is maintaining your code base and _starter_, you must copy those over to your local.  For instance:
    ```
    PROJECT_NAME=multitask
    STARTER_NAME=basicStarter
    MAINTAINER_REPOS=git@github.com:Maintainer
   
    CODE_REPO=$MAINTAINER_REPOS/$PROJECT_NAME
    STARTER_REPO=$MAINTAINER_REPOS/$PROJECT_NAME

    mkdir ~/ns
    STARTERS=~/ns/starters
    mkdir STARTERS
    
    STARTER=$STARTERS/basicStarter   
    cd $STARTERS
    git clone $STARTER_REPO

    mkdir ~/projects
    CODE=~/projects/$PROJECT_NAME
    git clone $CODE_REPO
    ``` 

    _Note_: the starter was derived from a template, and you will need it to test your custom code. 

2. If necessary, modify the path of the starter in your "ns file" (`$CODE/meta/ns.yml)`.  You should see the directory specified as a separate line in the ns file (`starter: <starter dir>`).  If the path `<starter dir>` is wrong, update it to `$STARTER`.

    **_Note_**: We recommend using the convention of creating a `~/ns` directory with the subdirectories `starters` and `templates` to simplify things.  Doing so removes the need for this step.

3. run an initial test:
    ```
    $ npx ns-flip test -c $CODE
    ```
    If it fails, contact the code base maintainer.  It probably means that either: (1) you have the wrong starter, or (2) they didn't give you an up-to-date generation of the code base.

# Modify Code and Test
Please read the [rules for custom code](Safe-Custom-Code).

Then start coding, running `npx ns-flip test -c $CODE` regularly.  If the test fails, see [Understanding Test Results](Understanding-Test-Results) for an explanation.

# Support
If you have any problems, please feel free to [ask for help on our community](https://spectrum.chat/ns-flip/support?tab=posts).
