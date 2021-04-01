# Atmospherics
Atmospherics is the system that simulates gasses in the station. The majority of the station consists of an air mixture consisting of nitrogen and oxygen, but other gasses such as carbon dioxide (CO2) or plasma can be found as well.


## Main features
* Storing of gasses on tiles and in containers
* Gas flow and pressure equalization
* Mixing of different gasses
* Piping and machinery for interacting with gasses


## Theory
Pressure, volume, amounts of gas (moles) and temperature are all related to each and their relationship can be defined with the following formula:

**PV=nRT**

where _**P**_, _**V**_ and _**T**_ are the pressure, volume and temperature; _**n**_ is the amount of substance; and _**R**_ is the ideal gas constant.


## Gas simulation flow
Each tile or pipe can have 5 different states:

**_Active_**:    	Tile is active; equalizes pressures, temperatures and mixes gasses

**_Semiactive_**:	No pressure equalization, but mixes gasses

**_Inactive_**:	Do nothing

**_Vacuum_**:    	Drain other tiles

**_Blocked_**:     Used for walls, skips calculation


### Gas simulation is done in 3 steps:
1. **Calculate flux**. First the difference in pressure for each neighbor is calculated for each tile/pipe with the active state. A tile or pipe can have a maximum of 4 different neighbors. Based on the pressure difference and the fluxEpsilon, the flux rate is determined.
2. **Simulate flux**. Based on the calculated flux in step 1, gas is added/removed from every active tile and added/removed to the neighbors. Affected tiles are set to active. Next, the temperature of every tile is equalized based on the difference and thermal base. Finally, based on the direction of the flux flows, a velocity vector is calculated (AKA space wind). 
3. **Simulate mixing**. As a last step, all semiactive and active tiles mix gasses with neighbors. To do this, the amount of moles of each individual gas is compared with a minimum threshold and mixed according to the mix rate. This way tiles that have equal pressure will still slowly spread and equalize gas amounts.


## Overview
![](https://lucid.app/publicSegments/view/7c78da1c-be7c-4b9a-8c68-c6043b96532d/image.png)
 
### Classes
**AtmosManager**	Core of the atmospherics system. Initializes tiles and pumps and makes sure that all know their respective neighbors. Runs the atmos loop on all tiles, pipes and machinery based a tick rate. Currently handles the visualization of gizmos as well.

**Gas** Contains all atmospherics related constants (e.g. mixture rate, thermal epsilon, flux drag).

**AtmosObject** Main class for tile-based atmos calculations where the gas simulation loop is performed. Every tile has an instance of this call. Each AtmosObject instance has one AtmosContainer for storage of gas. Ran by the AtmosManager every atmos tick.

**PipeObject**	Identical to AtmosObject, but instead is used for pipes. Pipes function identical as tiles but have a significantly smaller volume of gas storage and can break at excessive pressures. Ran by the AtmosManager every atmos tick.

**PipeGeneric**	Abstract class for pipes and atmos machinery. All share common functions such as setting connected pipes.

**ManifoldObject**	Example of atmos machinery. The class is used with the manifold game object for attaching different pipe layers together.

**PumpObject**	Another example of atmos machinery that moves gas between pipes. Class is used for all atmospheric pumps that run on the IAtmosLoop tick.

**IAtmosLoop**	Interface for initializing and running atmos machinery. Is run by the AtmosManager during every atmos tick. All machinery should implement this interface.


## Dependencies
1. **Tilemap**	The tilemap is used by the AtmosManager for getting instances of all tiles on the map and determining neighbors.
2. **Interactions**	The interactions system is only used to enable/disable pumps and other atmos machinery.

## Limitations
* The current atmos system has overlap and duplicate code. Tiles and pipes are highly similar but contain duplicate code. All initialization and tick updates should be handled by the IAtmosLoop which is not the case yet.
* The atmos system is not able to handle updates to the tilemap (i.e. deletion or creation of tiles)
* All tiles are initialized to a default air mixture at runtime. No custom gas mixtures can be set at launch yet.
