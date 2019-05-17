Welcome to the IPE wiki!

IPE manual URL: > http://ipe.otfried.org/manual/manual_27.html

Path to the stylesheets:

`C:\...\ipe-7.2.10-win64\ipe-7.2.10\styles`


Basic functions added by the stylesheets
1. Opacity
1. Colours


Still, no idea how to put multiple lines, tried \\ \ \n \par \hbox in both latex and normal mode.
-> Tabular (create table w/o borders)


What to put in a stylesheet:

`<?xml version="1.0"?>`

`<!DOCTYPE ipestyle SYSTEM "ipe.dtd">`

`<ipestyle name="Landscape">`

`<layout paper="1080 600" origin="0 0" frame="1080 600" skip="32" crop="no"/>`

`</ipestyle>`

Good shortcut to know

* File>Run Latex [Ctrl+L]
* Edit>Document properties [Ctrl+Shift+P]
* Edit>Style sheets [Ctrl+Shift+S]
* Edit>Update style sheets [Ctrl+Shift+U]

Movements and shape editing

    ______     ______     ______  
   /\  ___\   /\  == \   /\__  _\ 
   \ \  __\   \ \  __<   \/_/\ \/ 
    \ \_____\  \ \_\ \_\    \ \_\ 
 ____\/_____/   \/_/ /_/     \/_/ 
/\  ___\                          
\ \___  \                         
 \/\_____\                        
  \/_____/                        
                                  
* select
* resize
* rotate
* translate

Already included style sheets:

* basic.isy
* beamer.isy
* colors.isy
* decorations.isy
* note-paper.isy
* presentation.isy
* tikz-shapes.isy

Put your own style sheets in a new folder in that stylesheets folder to not be confused when modifying files

For the smallest grid option, add `tikz-shapes` and get 1pt grid, so small you have to zoom first before seeing it