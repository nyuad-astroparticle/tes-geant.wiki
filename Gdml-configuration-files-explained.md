# GDML files structure explained.

The general explanation for GDML files can be found in the [manual](https://gdml.web.cern.ch/GDML/doc/GDMLmanual.pdf). On this page we provide an explanation for project specific file structures. All of the files can be found under geometry folder of the repository.

## Geometry groups.

Each geometry group is given its own gdml file under a folder with the same name. A geometry group is a number of simple geometries that are combined into one mother volume under one gdml file for convenience. The reason is twofold:

1. It is easier to think in terms of geometry components when there is a need to modify them
2. If a group needs to be rotated or translated the transformation needs to be applied to the mother volume only keeping the relative positioning of components intact. 

### 1. TESE and TESB

A note: the actual TES's are not simulated at the moment and the TES and its substrate are used interchangeably both in this guide and the file names.

Both of the Transition edge sensor's substrates are given separate files. They consist of 5 layers of material. Two Silicon Nitrides as outer layers, two Silicon Oxide middle layers and one Silicon substrate inner layer. The only difference is size, while layer thicknesses are the same.

### 2. Copper Box

Copper box consists of a hollow copper box with thin walls, a host plate for the TES substrates and the TESE and TESB substrates themselves. Hence, whenever the copper box is imported these objects are imported with it.

### 3. Copper plate

Copper plate represents a 30mK plate that holds the copper box and helps to visually and geometrically identify the copper box's position in space. It might produce a small number of showers from particles hitting the copper plate, however, we have not tested this hypothesis. Nevertheless, it was present in the original experimental set up. 

### 4. Cryostat

The cryostat file is built from an stl file included in the geometry/cryostat folder. The stl file is a simplified version of the original CAD model of the cryostat. The simplification was done manually by removing:

* Screws
* Bolts
* Nuts
* Complicated geometry far away from the TES. 
* Small irregularities that could be fit with a simpler geometry

The stl file was then processed in MeshLabs to reduce the number of triangles in the tessellated solid. We used [cad-to-geant4-converter](https://github.com/tihonav/cad-to-geant4-converter/tree/master) to obtain the gdml file, which was then slightly modified to include the material directly in the volume section. 

### 5. Saber / bottom scintillators

They are modeling an [EJ-200 Scionix](https://scionix.nl/frame/) plastic scintillator of different sizes.



# Configuration 1. Cosmic ray run or Background run.

This configuration should be used with ADD_THORIUM option in `ccmake` disabled. Then cosmic rays using Cosmic Ray Shower Library is used to generate cosmic rays.

It includes:

* Copper box
* 2 TES's
* Copper plate
* Cryostat
* 3 Bottom plastic scintillators

![Config1](https://github.com/nyuad-astroparticle/tes-geant/blob/main/wiki_files/Config1.png)

# Configuration 2. Thorium run 

Should be used with ADD_THORIUM option in `ccmake` enabled. 
This configuration simulates the radioactive Thorium232 decay and its effect on the TES.

It includes:
* Copper box
* 2 TES's
* Copper Plate
* Cryostat
* 1 Muon saber plastic scintillator
* Thorium mantle

Thorium mantle material is set to vacuum in attempt to simulate mantle structure which consists of soft porous fabric that is not likely to stop electrons and gamma rays in any capacity.

There is no black scotch tape in the simulation that would prevent alpha particle from hitting the saber, instead we filter out alpha particles post-run in analysis. 

![Config2](https://github.com/nyuad-astroparticle/tes-geant/blob/main/wiki_files/Config2.png)

# Configuration 3

This file holds thorium and saber and currently is not supported

# Configuration 4

Is now redundant since in the newer version's copper box hosts the TES's by default 