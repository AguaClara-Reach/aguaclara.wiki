<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

  - [Entrance Tank and LFOM](#entrance-tank-and-lfom)
  - [Flocculator](#flocculator)
    - [Constants](#constants)
    - [water depth at the end of flocculator where it flows into the inlet channel of the sedimentation tank](#water-depth-at-the-end-of-flocculator-where-it-flows-into-the-inlet-channel-of-the-sedimentation-tank)
    - [This is the estimate for larger plants where the flocculator is as long as the sedimentation tanks. For lower flow plants we will need to reduce this length because of the constraint that the channels must be wide enough to construct.](#this-is-the-estimate-for-larger-plants-where-the-flocculator-is-as-long-as-the-sedimentation-tanks-for-lower-flow-plants-we-will-need-to-reduce-this-length-because-of-the-constraint-that-the-channels-must-be-wide-enough-to-construct)
    - [minimum and maximum ratios of distance between expansions to baffle spacing](#minimum-and-maximum-ratios-of-distance-between-expansions-to-baffle-spacing)
    - [width of the polycarbonate sheets used to make baffles](#width-of-the-polycarbonate-sheets-used-to-make-baffles)
    - [this is a reasonable constraint to keep the channel constructable by humans](#this-is-a-reasonable-constraint-to-keep-the-channel-constructable-by-humans)
    - [expansion minor loss coefficient for 180 degree bend](#expansion-minor-loss-coefficient-for-180-degree-bend)
- [this is the minimum temperature of the raw water](#this-is-the-minimum-temperature-of-the-raw-water)
  - [Sedimentation Tank](#sedimentation-tank)
  - [Filter](#filter)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Entrance Tank and LFOM

## Flocculator
### Channel Design
<!-- this is an estimate because it doesn't take into account drop in water height, is there a more exact method we should use -->
1. Calculate total volume of flocculator:
  <br> User Inputs: headloss, collision potential, temperature, plant flow rate
  <br> Constants: kinematic viscosity
  <br> Outputs: volume
  <!-- Monroe - is step 2 necessary in Python? How should we split up the work between YAML, Fusion, and Python? -->
  <!-- Minimum number of channels is 2 -->
2. Calculate the length of flocculator channels:
  <br> User Inputs: headloss, collision potential, temperature, plant flow rate
  <br> Constants: minimum flocculator width (for construction), depth of water at end of flocculator
  <br> Outputs: length of channel
  <!-- Again we're not sure which of these calculations should go in Python -->
3. Calculate total width of flocculator channels:
  <br> User Inputs: volume, length
  <br> Constants: depth of water at end of flocculator
  <br> Outputs: total width
4. Calculate minimum channel width to ensure H/S > 3:
  <br> User Inputs: plant flow rate, headloss, collision potential, temperature <!-- PI_vc is used to calculate minor loss coefficient -->
  <br> Constants: kinematic viscosity, minimum ratio of distance between expansions and baffle spacing, vena contracta orifice ratio, depth of water at end of flocculator, minimum flocculator width (for construction) <!-- need to compare constructability constraint with H/S constraint and take the largest --> <br> Outputs: minimum channel width
  <!-- pretty sure we can do this outside of Python -->
5. Calculate number of channels:
  <br> User Inputs: total width, minimum channel width
  <br> Outputs: number of channels
  <!-- Even though this is geometric we think we need it for the baffle design -->
6. Calculate actual channel width:
  <br> User Inputs: total width, number of channels
  <br> Outputs: actual channel width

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

## Filter
