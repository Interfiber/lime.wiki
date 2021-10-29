<h1 align="center">macros in lime</h1>
<p align="center">Creating Macros using lime</p>

## Creating macro files
Macro files are declared using ini syntax. To create a macro open up a text editor and create a new file, with a ini extension. All of the macro data should be declated under the ```macro``` section in the file. The example macro below will ATTEMPT to send 500 click requests per tick.
```ini
[macro]
name = "CoolMacro"
; What todo when the macro is active
rate = 3
failsafe = 900 
click_mouse = 100
```
The ```rate``` varible declares the amount of milliseconds between every tick. When a tick occurs it will execute the macro, like clicking the mouse.

## Remotly terminate the macro
When lime is running it will setup a keybind to quit lime, the keybind is ```Esc+Q```.

## Using the GUI editor
The GUI editor is a work in progress. Please check back later.