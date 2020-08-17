This page lists the functionality that you should check prior to releasing a module:

# Cherry Audio admin page
## Manufacturer settings

... Do you have a website page setup for module documentation?
... Do you have a contact process documented for any issues?
... 

TBC

# Voltage Module Designer

## Module-level properties

||Module Property|Check                           |Notes                                             |
|:-:|---------------|--------------------------------|--------------------------------------------------|
|:black_square_button:|Module Name    |The name of the module in the user's Voltage Modular UI|Check that this matches your marketing, website & training material!|
|:black_square_button:|Package Name   |Your package name should be based on your own domain and project name|
|:black_square_button:|Category       |The list of categories recent expanded in Voltage Modular 2. Have you set the most appropriate category? In particular: Where will users navigate to, to find your module?|
|:black_square_button:|Width          |Have you set the correct width for your module now that development and debugging is complete?||
|:black_square_button:|Can be Bypassed|Have you setup the module to be bypassable (recommended)||
|:black_square_button:|Copyright      |Set this to `(c) year {your company name}`||

## Features
|                     |Feature        |Check                           |Notes                                             |
|:-:                  |---------------|--------------------------------|--------------------------------------------------|
|:black_square_button:|Module bypass  |Does the bypass option on the module work correctly?|have you correctly implemented ProcessBypassedSample?|
|:black_square_button:|Tooltip Text   |Does every control have appropriate tool tip text?|Have you correctly implemented GetToolTipText?|
|:black_square_button:|Edit Values    |Does every control have appropriate edit value functionality?|Have you correctly implemented EditComponentValue?|
|:black_square_button:|Undo Values    |Does each control change undo correctly?|Do changes to the controls create a single undo node? Are all undo nodes named correctly in the UI?|
|:black_square_button:|Redo Values    |Does each control respond to redo correctly?|Suggestion: try saving a before/after preset and comparing the differences|
|:black_square_button:|Reset Values   |Does each control respond to a user reset request correctly?|Have you correctly implemented the Reset notification?|
|:black_square_button:|Randomized Values   |Does each control respond to a user randomisation request correctly?|Have you correctly implemented the Randomized notification?|

.. todo: Variations, Presets

|:black_square_button:|File management   |Does each control respond to file open/save/drag drop events?||


## Functionality

... Does your module do what it is meant to do?
... Jack connect, disconnect
... Are there any unexpected glitches in your sound playback. (Try not to kill user's speakers!)

.. todo: Do you deal with poly voice count changes gracefully?
.. todo: Do you deal with tempo changes

## Performance

... Does your module melt your computer when fully connected?
... Does your module consume CPU when bypassed?
... Can you adjust GUI performance levels to decrease the CPU overhead?

## Memory handling

... Is your module leaking?
... Dispose of streams...
... Close out timers...