To easily switch between different modpacks, create a new .bat file for each modpack that you want with the following script in it:
Batch:

    @rem Modpack with Factorio Mod Tool
    @rem Modify mods variable to make a list of required mods, whitespace delimited.

    @echo off

    setlocal EnableDelayedExpansion

    set mods=base

    set arg=--disable-all --ignore-error 7 
    for %%i in (%mods%) do (
	    set arg=!arg!-e %%i -i %%i 
    )

    factoriomodtool %arg:-i base =%

    pause

Shell:

    #!/bin/sh

    # Modpack with Factorio Mod Tool
    # Modify mods variable to make an array of required mods.

    mods=("")

    args="--disable-all --ignore-error 7"

    for str in ${mods}
    do
        args="${args} -i ${str} -e ${str}"
    done

    eval $(factoriomodtool $args)
    read junk
    exit $?

Change base in `set mods=base` to a list of ids of required mods. To get current enabled mods' ids, use `factoriomodtool --get-mods` and copy the output string into this script.

Whenever you want to change your modpack, execute the required script.

This script also creates download options for factoriomodtool, so you can send your modpacks to your friends and the script will automatically download missing mods.