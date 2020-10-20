If you have a code base generated from `ns-flip`, you don't need to know much about the tool to modify the code.  You really only need to run the one command `test`, and to understand how to make safe updates.

# Getting Started
1. Set up two directories locally.  You should get them from the person who maintains the code base: 
    * your code base (we'll call it `$CODE`)
    * the _starter_ from the one who built it (we'll call it `$STARTER`).  The starter was derived from a template, and you will need it to test your custom code.

2. Modify the path of the starter in your "ns file" (`$CODE/meta/ns.yml)`.  You should see the directory as line in that file (`starter: <starter dir>`).  If the path `<starter dir>` is wrong, simple update it to `$STARTER`.

3. Make sure this test passes:
```
$ npx ns-flip test -c $CODE
```
If that fails, contact the person who created the code base and tell them.  It probably means that either you have the wrong starter or they didn't give you an up-to-date generation of the code base.

4. Please read the [rules for custom code](Safe-Custom-Code).

Then start coding, remembering to run `npx ns-flip test -c $CODE` regularly! See [Understanding Test Results](Understanding-Test-Results) for an explanation.
