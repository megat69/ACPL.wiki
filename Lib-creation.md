# How to create an ACPL library

## Table of contents
1. [Things to know](https://github.com/megat69/ACPL/wiki/Lib-creation#things-to-know)
2. [How to create your lib](https://github.com/megat69/ACPL/wiki/Lib-creation#how-to-create-your-lib)
3. [How to publish your lib](https://github.com/megat69/ACPL/wiki/Lib-creation#how-to-publish-your-lib)

## Things to know
First thing to know, your lib has to be coded in Python.

If you use any external Python library, tell me, and I'll add them to the `setup.py`.

Then, keep in mind that every lib is run from the same folder as `main.py`.

## How to create your lib
First, you need to create a Python file.
This Python file follows the following conventions :
- It has to be a python file *(extension `.py`)*
- The name has to be in lower case, without symbols or numbers except the underline character (`_`).
- The name has to start by `lib_`.
- The first line of the file has to be its version, with this syntax : `version = "<version>"`
- The second line of the file has to be the lib type, and can be one of the following : 
    * `functions`, if the lib contains only functions ;
    * `variables`, if the lib adds only variables ;
    * `functions+variables`, if the lib adds both ;
    * ~~`modifiers`, if the lib adds modifiers.~~ *This one is currently unavailable !*

That's it for the rules, now, you can access some other things by different ways :
- If you want to access the current code line *(the word `lib` has been removed at the beginning of this line)*, you can type `var_line`. But I recommend you to do `line = var_line` and use the variable `line` created. It works better.
- If you want to access the user's defined variables or create new ones, just type `VARIABLES_CONTAINER`. As for the last one, I recommend you to do `variables_container = VARIABLES_CONTAINER` and use this variable `variables_container`. Also, do keep in mind that this variable is a dictionary.
   * If you touched or modified any of the user variables, they won't be modified anywhere. If you want to modify them, use this code at the end of your code : 
```python
with open("var_transfer.json", "w") as transfer_file:
    transfer_file.write(json.dumps(variables_container))
    transfer_file.close()
```


## How to publish your lib