# Raspberry Pi | Desktop LED selector

Python · Tkinter · RPi.GPIO

[View the Python source](led_selector.py)

A Tkinter interface maps colour choices to GPIO outputs. Selecting a colour activates one output and clears the other two. The program uses physical board numbering.

## Checking the interface

Trace each button callback and compare its three output values. Then test consecutive selections to check that the previously active colour switches off. The program requires a Raspberry Pi GPIO environment for hardware testing.
