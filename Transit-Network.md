The CALM transit network was transferred from Emme to VISUM and contains .

## Changes from Emme

Changes to the VISUM network to match the Emme implementation are documented on the [Network Changes](Network-Changes) page.

### Allowed Modes

The `TSysSet` field in VISUM specifies which, if any, transportation modes are allowed to use a particular link. Most links allow a (auto), b (bus), Walk, and Bike modes. Some links provide connectivity to transit nodes, which is represented by the w (walk to transit) mode. The a, b, and w modes are preserved from Emme while the Walk and Bike modes allow for non-motorized skimming in VISUM. Walk is allowed regardless of one-way vehicle operation on non-freeway links. Similarly, Bike is allowed on most auto links in the allowed direction, but not on freeway links.

## VISUM Network Attributes

 - **TypeNo** - type number, which can be used to set attributes of all links with the same type to avoid mistakes
 - **TSysSet** - set of allowed transportation systems/modes
 - **V0PrT** - free-flow speed for private transport systems (non-transit vehicles)
 - **EMME_HEADWAY** - headway, in minutes, from Emme network used in [Time Profiles](#time-profiles)
 - **EMME_DWELL** - dwell time, in minutes, from Emme network for each [Line Route Item](#time-profiles)
 - **EMME_TTF_FACTOR** - factor from Emme network used in [Transit Time Functions](#transit-time-functions)

## Stop Points and Stop Areas

Stops, stop points, and stop areas define locations where boarding and alighting is allowed. These objects are connected to zones and walk links by walk connectors.

## Line Routes

Line Routes define each transit route as an ordered list of stops and route points. Each line has at least one line route, but may have more than one. Line Routes have their own attributes, such as the name of the route, and a time profile. Additionally, Line Routes have items (stops) along the route. The Line Route Items hold information about dwell time, boardings, alightings, and continuing passengers.

## Time Profiles

Time Profiles hold temporal attributes for line routes. The Time Profile in this network contains the headway attribute. Time Profiles also have items for each stop, holding the arrival and departure times at each stop.

### Transit Time Functions

Transit time functions have been transferred from Emme to VISUM. These functions increase transit travel time on links by a fixed factor to account for reduced vehicle speeds and dwell time at bus stops. This is implemented in the PuT skim and assignment procedures using the formula `([LENGTH] / [V0PRT]) * 60) / [MAX:LINEROUTEITEMS\EMME_TTF_FACTOR]` for links where the `EMME_TTF_FACTOR` attribute is defined. The TTF is defined in the Line Route Items list, accessible by right-clicking on **Lines**, then Lists, then Line Route Items.

There are two factors in use:

```
  default - [Auto t0]
  1 - [Auto t0] / 0.90
  2 - [Auto t0] / 0.75
```

This factor is applied by first calculating `t0forPuT` in minutes as `((miles / mph) * 60) / TTF`:

```
  IF(
    [MAX:LINEROUTEITEMS\EMME_TTF_FACTOR] > 0,                           # if Emme TTF is set (there may be multiple Line Route Items per link)
    (([LENGTH] / [V0PRT]) * 60) / [MAX:LINEROUTEITEMS\EMME_TTF_FACTOR], # then, calculate free-flow speed divided by the max of Emme TTF
    ([LENGTH] / [V0PRT]) * 60                                           # else, calculate free-flow speed without factor
    )
```

Then the **Set Run and Dwell Times** procedure is run with these settings:

![](images/VISUM-transit-run-times.png)

Link run times are set by converting `t0forPuT` (in minutes) to seconds.

Stop dwell times are set by using the `EMME_DWELL` (likely actually in minutes) in seconds.
