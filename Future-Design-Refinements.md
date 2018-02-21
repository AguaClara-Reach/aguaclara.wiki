# Flocculator, Entrance Tank, and LFOM
## LFOM Head Loss
The head loss of the LFOM is currently an optional input. In the old design engine the head loss was calculated based on plant flow rate, so recreating this calculation would improve the design over the constant of 20 cm that is currently used.

## Entrance Tank Length
The length of the entrance tank is defined in optional inputs as the maximum length possible (the length needed for a 60 L/s plant). An improved design would use the plant flow rate and other hydraulic parameters to determine a variable rather than constant length for the entrance tank.

## Rounding and Tolerances
Many design parameters will ended up being rounded for construction purposes. For example, the length of a plate settler should probably be rounded to the nearest centimeter. In order to achieve this values should be rounded or tolerances should be used in order to ensure that construction will work correctly with the design code's outputs.