<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Entrance Tank and LFOM](#entrance-tank-and-lfom)
- [Flocculator](#flocculator)
- [Sedimentation Tank](#sedimentation-tank)
- [Filter](#filter)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Entrance Tank and LFOM

## Flocculator
### Taken from 4540 Hydraulic Flocculation Design challenge
### head loss through the flocculator
headloss_floc_BOD = 40 * u.cm

### collision potential based on recent designs for AguaClara Plants
Gt_BOD = 37000

### water depth at the end of flocculator where it flows into the inlet channel of the sedimentation tank
height_floc_end = 2 * u.m
$$five$$

### This is the estimate for larger plants where the flocculator is as long as the sedimentation tanks. For lower flow plants we will need to reduce this length because of the constraint that the channels must be wide enough to construct.
length_channel_max = 6 * u.m

### minimum and maximum ratios of distance between expansions to baffle spacing
Pi_HS_min = 3
Pi_HS_max = 6

Pi_vc = pc.RATIO_VC_ORIFICE
Pi_vc_baffle = Pi_vc**2

### width of the polycarbonate sheets used to make baffles
width_PC_sheet = 1.067*u.m

### this is a reasonable constraint to keep the channel constructable by humans
width_floc_min_BOD = width_PC_sheet / 2
width_floc_max_BOD = width_PC_sheet

### expansion minor loss coefficient for 180 degree bend
K_e = (1 / Pi_vc_baffle - 1)**2

# this is the minimum temperature of the raw water
T_BOD = 15* u.degC


## Sedimentation Tank

## Filter
