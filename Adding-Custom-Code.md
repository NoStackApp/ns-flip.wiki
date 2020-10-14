Customizing Generated Code
--------------------
If you have a code base generated from `ns-flip`, the only thing that you have to know about is the rules for being certain that your code will be properly preserved.

Fortunately, there's a quick sanity check built into the system.  To get started, install ns-flip:
```
$ npm install -g ns-flip
```
Then you can test your code for compatibility with the rules for custom code whenever you'd like:
```
$ ns test -c <code directory>
```
# Safe Custom Code
You can see the rules for [safe custom code](Safe Custom Code).

# Understanding `ns test` Results
