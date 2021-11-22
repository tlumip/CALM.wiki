The CALM transit network was [transferred from Emme](Network-Changes) to VISUM and contains 19 routes with 837 total stops.

## VISUM Transit Network Attributes
VISUM links have the following built-in attributes that affect transit routing:

 - **TSysSet** - set of allowed transportation systems/modes
 - **V0PrT** - free-flow speed for private transport systems (non-transit vehicles)

### Emme Attributes

These attributes were transferred from Emme (or created) to replicate Emme's transit implementation in VISUM:

 - **EMME_HEADWAY** - headway, in minutes, from Emme network used in [Time Profiles](#time-profiles)
 - **EMME_DWELL** - dwell time, in minutes, from Emme network for each [Line Route Item](#line-routes)
 - **EMME_TTF_FACTOR** - factor from Emme network used in [Transit Time Functions](#transit-time-functions)

## Stop Points and Stop Areas

Stops, stop points, and stop areas define locations where boarding and alighting is allowed. These objects are connected to zones and walk links by walk connectors.

### Walk Connectors

Walk connectors are used to create paths to and from transit stops. These are required to access the transit system from zones when VISUM assignment settings do not allow using other walk links to access transit stops.

Walk speeds on these connectors are typically set at 3 mph, but [Centroid Connector times](Auto-Network#centroid-connector-times) may be updated manually per connector.

As calibrated to match skimming and assignment in Emme, the CALM model currently does not allow walking between zones to access transit stops. This setting can be found in the general procedure sequence settings in `/visum/procedures/put_skim.xml` and `put_assignment.xml` under PuT Settings > Assignment > Walk Links.

![](images/VISUM-transit-walk-links.png)

## Line Routes

Line Routes define each transit route as an ordered list of stops and route points. Each line has at least one line route, but may have more than one. Line Routes have their own attributes, such as the name of the route, and a time profile. Additionally, Line Routes have items that are segments between stops. The Line Route Items hold information about dwell time, boardings, alightings, and continuing passengers.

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

Although dwell times are likely represented in minutes, using `60 * EMME_DWELL` (converting to seconds) as the dwell time resulted in longer than expected run times for transit routes. Since the TTFs are meant to include dwell times, either the TTFs should be used without added dwell time or the TTFs should not be used and meaningful dwell times should be added.
