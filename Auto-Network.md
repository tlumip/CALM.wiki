The CALM auto network was [transferred from Emme](Network-Changes) to VISUM and contains 5,396 links representing Interstates, highways, and arterial roads in the region.

## VISUM Link Attributes

VISUM links have the following built-in attributes:

 - **TypeNo** - type number, which can be used to set attributes of all links with the same type to avoid mistakes and determines the [VDF](#volume-delay-functions)
 - **TSysSet** - set of allowed transportation systems/modes
 - **NumLanes** - number of lanes (in the direction of travel)
 - **CapPrT** - directional capacity for private transport systems (non-transit vehicles). The directional capacity is [calculated](#emme-attributes) from Emme's per-lane capacity for peak or daily time periods.
 - **V0PrT** - free-flow speed for private transport systems (non-transit vehicles)

### Emme Attributes
Some Emme attributes are carried over from the Emme network as VISUM user-defined attributes.

| VISUM Attribute | Alias | Calculation |
|-----------------|-------|-------------|
| Emme_Data1 | FreeFlowSpeed | Auto connector speed = (Link Length/Emme_Data1)*60*60 (connectors only) |
| Emme_Data2 | DailyPerLaneCap | Daily **CapPrT** = Emme_Data2 * NumLanes, up to 9999 |
| Emme_Data3 | PeakPerLaneCap | Peak **CapPrT** = Emme_Data3 * NumLanes, up to 9999 |

VISUM connectors don't have a built-in speed attribute (V<sub>0</sub>PrT on links), so we use the Emme auto free-flow speed (Emme_Data1) in the `connector_times.xml` procedure.

Link capacities (CapPrT) change based on time period (daily or PM peak) and are set by running either `set_daily_capprt.xml` or `set_peak_capprt.xml` procedure before assignment. Daily capacity is the Emme daily per-lane capacity (Emme_Data2) multiplied by the number of lanes. Peak capacity is peak per-lane capacity (Emme_Data3) multiplied by the number of lanes.

## Volume Delay Functions

There are 5 VDFs in use for auto assignment in VISUM. The VDF used in assignment is determined by the link's Type Number. Links with Type 1 use VDF number 1. The equations based on the standard Bureau of Public Roads (BPR) function are defined in the table below:

| VDF No | Function                                                                       |
|--------|--------------------------------------------------------------------------------|
|   1    | t<sub>cur</sub> = t<sub>0</sub> &times; (1 + 0.05 &times; (v/c)<sup>10</sup>)  |
|   2    | t<sub>cur</sub> = t<sub>0</sub> &times; (1 + 0.83 &times; (v/c)<sup>5.5</sup>) |
|   3    | t<sub>cur</sub> = t<sub>0</sub> &times; (1 + 0.56 &times; (v/c)<sup>3.6</sup>) |
|   4    | t<sub>cur</sub> = t<sub>0</sub> &times; (1 + 0.83 &times; (v/c)<sup>2.7</sup>) |
|   5    | t<sub>cur</sub> = t<sub>0</sub> &times; (1 + 0.71 &times; (v/c)<sup>2.1</sup>) |

  where  **t<sub>cur</sub>** is the congested travel time, **t<sub>0</sub>** is the free-flow travel time, and **v/c** is the volume-to-capacity ratio.

In VISUM, VDFs are stored alongside the skimming and assignment procedure sequence definitions. Follow these steps to verify and/or modify the VDFs used in assignment:

1. Open the input version file `/visum/CALM.ver` in VISUM.
2. ![](images/VISUM-procedure-sequence.png) Open the procedure sequence window, which is a way of creating macros in VISUM's GUI for repeated tasks or to implement a complete demand and assignment model. The sequence is empty in the input file.
3. Click on the Open folder icon to open the auto assignment procedure file, located at `/visum/procedures/prt_assignment.xml`.
4. ![](images/VISUM-general-procedure-settings.png) Click on the General Procedure Settings icon to open the dialog box.
5. Expand the **PrT settings** section and click on **Links VD Functions**.
  - ![](images/VISUM-VDF-dialog.png)
6. Save any changes to the _procedure sequence_ by clicking on the save icon within the procedure sequence window. Generally, ensure that settings are the same between skimming and assignment procedures. **Do not save the version file.** The procedure sequence within the version file should remain empty to avoid issues with future model runs and prevent accidental modifications to output files, such as accidentally running an assignment procedure.

## Centroid Connector Times

VISUM offers a global speed setting for centroid connector links with a default speed of 31 mph. Centroid connectors had individually-set custom speeds in the Emme implementation of CALM. To replicate this in VISUM, connector times can be calculated based on a per-connector speed variable.

In the centroid connectors list, the `Emme_Data1` variable is the connector speed in miles per hour transferred from Emme. The Connector Times procedure calculates connector times in seconds using this speed for autos:

```
Auto connector speed = ([LENGTH]/[EMME_DATA1])*60*60
```

Length (in miles) divided by speed (in miles per hour) yields travel time in hours, which is then multiplied by 60*60 to yield time in seconds.

Connector times for other modes use fixed speeds of 10 mph for bikes and 3 mph for walking:

```
Bike connector speed = ([LENGTH]/10)*60*60
WalkToTransit connector speed = ([LENGTH]/3)*60*60
Walk connector speed = ([LENGTH]/3)*60*60
```
There is an [existing procedure](https://github.com/RSGInc/CALM/blob/main/template/visum/procedures/connector_times.xml) for setting connector times in the model files. If `setConnectorTimes` in the [Settings file](Properties#Added-settings) is TRUE, this procedure will run before skimming and assignment. The procedure can also be run on the input version file or times can be updated manually. If this is the case, disable the automated procedure by setting `setConnectorTimes` to FALSE.
