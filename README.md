# Raspberry Pi | Desktop LED selector

SIT210 Task 5.2C · Python · Tkinter · RPi.GPIO

[View the Python source](Task5.2C-making%20GUI.txt)

A Tkinter interface maps colour choices to GPIO outputs. Selecting a colour activates one output and clears the other two. The program uses physical board numbering.

## Checking the interface

Trace each button callback and compare its three output values. Then test consecutive selections to check that the previously active colour switches off. The source is stored as a text file and requires a Raspberry Pi GPIO environment for hardware testing.
