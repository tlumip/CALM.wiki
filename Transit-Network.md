The CALM transit network was transferred from Emme to VISUM and contains .

## Changes from Emme

Changes to the VISUM network to match the Emme implementation are documented on the [Network Changes](Network-Changes) page.

### Allowed Modes

The `TSysSet` field in VISUM specifies which, if any, transportation modes are allowed to use a particular link. Most links allow a (auto), b (bus), Walk, and Bike modes. Some links provide connectivity to transit nodes, which is represented by the w (walk to transit) mode. The a, b, and w modes are preserved from Emme while the Walk and Bike modes allow for non-motorized skimming in VISUM. Walk is allowed regardless of one-way vehicle operation on non-freeway links. Similarly, Bike is allowed on most auto links in the allowed direction, but not on freeway links.

## VISUM Network Attributes

 - **TypeNo** - type number, which can be used to set attributes of all links with the same type to avoid mistakes
 - **TSysSet** - set of allowed transportation systems/modes
 - **CapPrT** - directional capacity for private transport systems (non-transit vehicles). The capacity is calculated automatically from Emme's per-lane capacity.
 - **V0PrT** - free-flow speed for private transport systems (non-transit vehicles)

## Line Routes

## Line Route Items

### Transit Time Functions

Transit time functions have been transferred from Emme to VISUM. These functions increase transit travel time on links by a fixed factor to account for reduced vehicle speeds and dwell time at bus stops. This is implemented in the PuT skim and assignment procedures using the formula `([LENGTH] / [V0PRT]) * 60) / [MAX:LINEROUTEITEMS\EMME_TTF_FACTOR]` for links where the `EMME_TTF_FACTOR` attribute is defined. There are two factors in use: `0.9` for highway links and `0.75` for other facility types. In effect, this is multiplying free-flow travel time by `1.11` or `1.33`, respectively. The TTF is defined in the Line Route Items list, accessible by right-clicking on **Lines**, then Lists, then Line Route Items.
