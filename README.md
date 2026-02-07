# Proton Custom Executable Shim

## Important Note:

This is a fork of https://gitlab.com/jrgd/proton-custom-exe-shim in case any changes are required to better target the HModLoader environment.

## What is This?

The file 'shim' is a bash script that allows for custom injection of EXE binaries into Proton games through Steam *without* having to circumvent the name of the target executable or launch outside of Steam in any capacity.

It allows for easy launcher additions or custom installers to be ran *through* the game's Proton prefix *through* Steam seamlessly. This means that actions like running a game through a mod launcher can now be done with minimal jank. Just follow the basic usage to get things setup.

This shim method should allow for environment variables and launch arguments to be passed through to the game. It will also allow Steam Overlay and Steam Input to pass through as well for as long as they are enabled.

## Basic Usage

1. Copy the 'shim' file into the game directory of your choosing
2. Set the following as your game's Steam launch arguments: `./shim %command%`
3. Launch the game once to generate a 'target' file
4. After closing the game, edit the 'target' file to the path of the custom executable you wish to launch from Steam
5. Add any environment variables and launch arguments in Steam as necessary (syntax: `[<ENV_VARS>] ./shim %command% [<launch-args>]`)
6. Launch your custom EXE file as the game by pressing 'Play' in Steam

A Shortened copy of this section is included as comments in the header of the 'shim' file.

## Can I Use This For My Project or Redistribute

Sure. This project follows the MIT license, which generally boils down to letting you do anything you want with the software as long as you keep a copy of the attribution and license attached. A copy is provided as comments in the header of the 'shim' file itself.
