The release tags are something like the following:

* 1.0.0
* 1.5.0
* 1.6.1
* 1.7.9
* 2.0.0

and so on...

We have 3 numbers separated by dot. Each position has a meaning:

> ## A.B.C

### C - Minor Code Change
This refers to the minor code changes. Usually when editing a couple of lines of code or a couple of files.

### B - Medium Code Change
When you add a couple of new significant files to the repository.

###  A - Major Code Change
When you add a lot of significant new files or entire folders.


***

**Changes like:** 

* "I badly wrote some comment and I am going to edit", 
* "I don't like that spacing in my code...",
* "I want to format this .md file in a different way..."

etc...

are considered as Less then Minor Changes (D, E, F Class and so on...).

In this case a release tag is not necessary, a commit will be enough.
