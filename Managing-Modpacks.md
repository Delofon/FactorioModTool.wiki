To easily switch between different modpacks, create a new .bat file for each modpack that you want with the following script in it:

    @rem Modpack with Factorio Mod Tool

    @rem Change mods variable to a list of required mods, whitespace delimited.

    @echo off

    setlocal EnableDelayedExpansion

    set mods=base

    set arg=--disable-all --ignore-error 7 
    for %%i in (%mods%) do (
	    set arg=!arg!-e %%i -i %%i 
    )

    factoriomodtool %arg:-i base =%

    pause

Change base in `set mods=base` to a list of ids of required mods. To get current enabled mods' ids, use `factoriomodtool --get-mods` and copy the output string into this script.

Whenever you want to change your modpack, launch the required .bat file.

This script also creates download options for factoriomodtool, so you can send your modpacks to your friends and the script will automatically download missing mods.