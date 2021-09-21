The CALM auto network was transferred from Emme to VISUM and contains 5,396 links representing Interstates, highways, and arterial roads in the region.

## Changes from Emme

Changes to the VISUM network to match the Emme implementation are documented on the [Network Changes](Network-Changes) page.

### Allowed Modes

The `TSysSet` field in VISUM specifies which, if any, transportation modes are allowed to use a particular link. Most links allow a (auto), b (bus), Walk, and Bike modes. Some links provide connectivity to transit nodes, which is represented by the w (walk to transit) mode. The a, b, and w modes are preserved from Emme while the Walk and Bike modes allow for non-motorized skimming in VISUM. Walk is allowed regardless of one-way vehicle operation on non-freeway links. Similarly, Bike is allowed on most auto links in the allowed direction, but not on freeway links.

## VISUM Network Attributes

 - **TypeNo** - type number, which can be used to set attributes of all links with the same type to avoid mistakes
 - **TSysSet** - set of allowed transportation systems/modes
 - **CapPrT** - directional capacity for private transport systems (non-transit vehicles). The capacity is calculated automatically from Emme's per-lane capacity.
 - **V0PrT** - free-flow speed for private transport systems (non-transit vehicles)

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
