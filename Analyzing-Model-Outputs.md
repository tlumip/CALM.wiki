## Reporting script

(excludes University model outputs)

## Skims and Demand Matrices

Skims and demand matrices in OMX format are located in `/outputs/matrices`. Demand matrices are named `demand_daily`, which includes daily trips for auto and transit, and `demand_peak`, which includes peak auto trips. When the peak and off-peak transit assignment [setting](Model-Parameters) is enabled, `demand_peak` will include peak transit demand.

## Loaded VISUM Networks

VISUM output networks are located in `/outputs/networks` and include auto and transit assignments by time of day, depending on settings. Output networks contain VISUM objects that  

### VISUM Objects


- Links: Auto volumes, transit volumes by link
- Line Routes: transit boardings by lines
- Line Route Items: transit boardings by stop
- Computing/exporting total mode share, VMT, VHT
