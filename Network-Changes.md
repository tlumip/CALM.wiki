ODOT delivered a VISUM version file containing links, nodes, zone centroids, connectors, and transit routes from Emme. No geographic edits were made to links/nodes. The following attributes and settings were modified:

## Geographic Projection

The network had already been projected in the OGIC coordinate system. The VISUM projection setting was updated to reflect this.

## Transport Systems (Modes)

Bike and Walk modes were added to allow for separate bike and walk skims based on links where these modes are allowed.

## Link Types

Modified [Volume Delay Functions](Auto-Network#volume-delay-functions) (each link type uses one VDF) to match Emme.

## Link Attributes

Auto capacities (`CapPrT`) are calculated before assignment in a procedure sequence, which converts the Emme per-lane capacity to directional capacity for VISUM.

`t0forPuT` is a procedure-calculated attribute for transit speed. See [Transit Skim/Assignment Settings](#transit-skimassignment-settings).

`TCURFORPUT` is not used.

## Additional Links

In VISUM, all links have a complementary link in the opposite direction, regardless of whether that link is needed in the network. Transport systems should be removed from these links if necessary. There are 410 of these links added in the VISUM network:

- 307 walk to transit links, which allow walking connections in downtown transit hubs
- 38 freeway links, which are wrong-way I-5 links
- 1 minor arterial link, which is the wrong-way in a slip lane
- 64 ramp links, which are wrong-way I-5 ramps

The auto mode has been removed where travel in the added direction is not allowed. These links should not impact auto assignment. However, walk links added in the opposite direction some may allow some faster walk paths.

## Turns

U-Turns (type 4) were prohibited in the network by removing the `a` mode (Auto) from allowed transport systems for these turns. Additionally, wrong-way turns were disabled on freeway ramps and to one-way links.

## Connectors

Connector free-flow times (`t0`) were updated using connector speeds from the Emme network. This allows for custom speeds on connectors rather than a global speed setting for connectors.

## Line Route Items (Transit)

`EMME_DWELL` is an attribute transferred from Emme. Although dwell times are supposed to be included in transit run times, these add additional time. Emme dwell is stored in minutes, but was applied in seconds because this best aligned with Emme skims.

## Time Profiles (Transit)

`EMME_TTF_FACTOR` is an attribute in each line's time profile, which is used in setting transit run times.

It is originally specified as a factor to be multiplied by the auto free-flow time:

_from the JEMnR Model User's Guide:_

| Attribute | Description | Value | Notes |
|-----------|-------------------------------------------------|-----------------------------------------------------------------------|-----------------------------|
| ttf       | Transit time function number on links and turns | 0 – Use default speed<br/> 1 – 1.11\*Auto time<br/> 2 – 1.33\*Auto time | Specify the transit travel time function to reflect the level of roadway congestion on transit travel times. Usually it is set to<br/> 1 – for Interstate and State Highways<br/> 2 – for all other facility types<br/> Set to zero if default speed is to be used. |

As imported from Emme and implemented, however, the inverse is used:

```
  1 - [Auto t0] / 0.90
  2 - [Auto t0] / 0.75
```

The effect is the same as originally specified.

## Transit Skim/Assignment Settings

These settings are held in the skimming and assignment procedure sequences.

Transit skimming and assignment uses VISUM's **Headway** method. Each line's time profile has an `EMME_HEADWAY` attribute that stores the headway length in minutes. Emme assumes an average wait time of half the headway, while VISUM applies one of a set of user strategies to minimize wait time. This accounts for actual behavior of people using transit, such as knowing scheduled times and coordinating transfers. The amount of information available to riders is a setting for transit skimming and assignment.

![](images/VISUM-transit-headway-assignment.png)

We tried multiple combinations of settings and passenger strategies, including the "constant headways" option. "None - Optimal strategies" matched Emme skim results best. This means that passengers do not have information about their expected wait and headways are exponentially distributed rather than being constant, according to the VISUM 2020 Manual. A property of this is "memorylessness", meaning in this case that the expected wait time is not dependent on the last arrival.

The network in Emme relied on transit time factors to calculate transit run times on links. The transit run time is meant to include dwell times, per the JEMnR documentation, by increasing time and decreasing speed for the transit mode:

> Because the dwell time at stops and layover times are reflected in the average speed, the dwt and lay attributes are set to the minimum values of .01 and 0, respectively.

_JEMnR User's Guide (p. 55)_

`t0forPuT` is calculated in minutes as `((miles / mph) * 60) / TTF`:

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
