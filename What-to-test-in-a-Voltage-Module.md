This page lists the functionality that you should check prior to releasing a module:

# Cherry Audio admin page
## Manufacturer settings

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

## Functionality

... Does your module do what it is meant to do?