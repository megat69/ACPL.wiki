## Overview

You can download and install libs through the console commands.

Type `lib install <lib>` to install one and `lib update <lib>` to update one.

To use one, declare at the beginning of your program `$use: <lib>`.
If you use a new function given by this lib, type `lib <this function>`.

Everyone can submit his lib on the [Discord](https://discord.gg/MBuKcUn), and I'll publish it every time (except some obvious exceptions (not enough optimized, dangerous, or NSFW)) ! [Tutorial here.](https://github.com/megat69/ACPL/wiki/Lib-creation)

**Actual disponble libs :**

- String : basic string manipulations
- Wait_until_user_input : gives a new funtion to wait until user input.
- Run_file : gives a new function to run another code file.
- Os : Allows you to run a system command.
- Colors : Allows you to put colors in your prints or variables ONLY IF the `use-colors` in the `startup.acpl-ini` is set to `True`.
- Files : Basic file manipulations. *Does not work very well*

## String
This lib adds two modifiers to the variables : 
- `--lower` sets the variable in lower case
- `--upper` sets the variable in upper case

## Wait_until_user_input
This lib gives a brand new function : `wait_until_user_input`.

This function, as its name suggests, pauses the program until the user types "Enter".

**Syntax :**
`lib wait_until_user_input`

## Run_file
This lib gives a new function : `run_file`.

This function, as its name suggests, allows you to run a specific acpl file.

**Syntax :**
`lib run_file <file>`

## Os
This lib allows you to run a system command.
It can be anything you can use in windows command prompt, or Linux bash, or anything.

**Syntax :**
`lib os <command>`

## Colors
This lib allows you to put colors in your prints or variables ONLY IF the `use-colors` in the `startup.acpl-ini` is set to `True`.

Do remember to do `lib colors` just underneath the `$use: colors` if you want to access them.

The colors take the appearance of variables.

Disponible colors and formatting : 
- `bcolors.HEADER` : Pink
- `bcolors.OKBLUE` : Dark blue
- `bcolors.OKGREEN` : Light green
- `bcolors.WARNING` : Yellow
- `bcolors.FAIL` : Red
- `bcolors.BOLD` : Bold
- `bcolors.UNDERLINE` : Underline
- `bcolors.ITALICS` : Italics
- `bcolors.ENDC` : **The exception :** You always need to finish by this to remove the formatting. If you don't you'll see some errors.

**Syntax :**
`print({bcolors.FAIL}{bcolors.BOLD}Critical error !{bcolors.ENDC})`

## Files
This lib allows some basic file manipulations. *Remember, it does not work very well !*

Disponible commands : 
- Read : Reads a specific line of the file and returns it into a variable.
- Write : Rewrites the entire file.

**Syntax :**

`lib read <file> <method> <line_number> <return_variable>`

`lib write <file> <content>`