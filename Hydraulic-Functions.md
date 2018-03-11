<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

  - [Entrance Tank and LFOM](#entrance-tank-and-lfom)
  - [Flocculator](#flocculator)
  - [Sedimentation Tank](#sedimentation-tank)
  - [Filter](#filter)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Entrance Tank and LFOM
1. Calculate total volume of entrance tank:
  <!--this volume needs to take into account both the volume of water required
  for an ET, but also the volume of ETF that the ET will take up (because it is
  necessary in the later flocculator calculations) -->
  we do not know how to do this yet. note that this must include the LFOM

2.
## Flocculator
### Channel Design
<!-- this is an estimate because it doesn't take into account drop in water height, is there a more exact method we should use -->
1. Calculate total water volume of flocculator:
  <br> User Inputs: headloss, collision potential, temperature, plant flow rate
  <br> Constants: kinematic viscosity
  <br> Outputs: volume
  <!-- Monroe - is step 2 necessary in Python? How should we split up the work between YAML, Fusion, and Python? -->
  <!-- Minimum number of channels is 2 -->
2. Calculate total volume of ETF (Entrance Tank, LFOM, and Flocculator structure):
  <br> Inputs: total water volume of flocculator and total volume of ET
  <br>
  <br>
3. Calculate total width of flocculator channels:
  <br> Inputs: total volume of ETF, length of flocculator
  <br> Constants: depth of water at end of flocculator
  <br> Outputs: total width
4. Calculate minimum channel width to ensure H/S > 3:
  <br> User Inputs: plant flow rate, headloss, collision potential, temperature <!-- PI_vc is used to calculate minor loss coefficient -->
  <br> Constants: kinematic viscosity, minimum ratio of distance between expansions and baffle spacing, vena contracta orifice ratio, depth of water at end of flocculator, minimum flocculator width (for construction) <!-- need to compare constructability constraint with H/S constraint and take the largest --> <br> Outputs: minimum channel width
  <!-- pretty sure we can do this outside of Python -->
5. Calculate number of channels:
  <br> Inputs: total width, minimum channel width
  <br> Outputs: number of channels
  <br> Equation: floor(total width/minimum channel width/2) * 2
  <!-- Even though this is geometric we think we need it for the baffle design -->
6. Calculate actual channel width:
  <br> User Inputs: total width, number of channels
  <br> Outputs: actual channel width
7. Calculate the length of the ET (volume including LFOM and sloped bottoms)
<!-- We do not know if this is the correct equation but we think this is the right approach -->
  <br> Eq: total vol of ETF / (channel width * (water depth at end + headloss)
  <br>

### Baffle Design
  <!-- based on the largest allowable H/S ratio -->
1. Calculate maximum distance between expansions:
  <br> User Inputs: plant flow rate, headloss, collision potential, temperature, actual channel width
  <br> Constants: kinematic viscosity, vena contracta orifice ratio, maximum ratio distance between expansions and baffle spacing <!-- PI_vc is used to calculate minor loss coefficient -->
  <br> Outputs: max distance between expansions
2. Calculate minimum number of expansions per baffle space:
  <br> User Inputs: max distance between expansions
  <br> Constants: depth of water at end of flocculator
  <br> Outputs: number of expansions
3. Actual distance between expansions (given integer req):
  <br> User Inputs: number of expansions
  <br> Constants: depth at the end of flocculator
  <br> Outputs: actual distance between expansions
4. Calculate spacing between baffles
  <br> User Inputs: velocity gradient, actual distance between expansions, actual channel width
  <br> Constants: kinematic viscosity, vena contracta orifice ratio
  <br> Outputs: baffle spacing
  <!-- pretty sure we can do this outside of Python -->
5. Calculate number of baffle spaces:
  <br> User Inputs: number of channels, channel length, baffle spacing
  <br> Outputs: number of baffle spaces

## Sedimentation Tank

To Do:
- constants.py
   - Add "BOD" onto basis of design parameters 
      - Specifically for the diffusers. 
- H2Flows 4540 final project
   - Add and check input variables
   - Take Inlet Width and Outlet Width and incorporate this into `constants.py` file as BOD parameters
- sed.yaml
   - Update the sed.yaml to reflect Inlet Width and Outlet Width from h2Flows
   - Populate sed.yaml with all knowns 
   - Ensure that all parameters required are present
- sed.py
   - write necessary functions 

## Filter
