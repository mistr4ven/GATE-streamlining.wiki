# Purpose
As it is entirely possible to merge individual GATE simulations together, the application of divide-and-conquer becomes possible, substituting one simulation computing a large amount of particles with multiple simulations computing less particles per simulation (from now on denoted as *splits*). This is the focus of the preprocessing step.
To achieve this, three core steps were implemented:
1. Creation of simulation macros and output folder structure.
2. Running the individual simulations.
3. Merging the individual simulations.
<details>
<summary>Program flowchart</summary>
[[/images/preprocessing.jpeg]]
</details>

# Usage
To run the preprocessing program, navigate to the corresponding project folder and run `preprocessing/main.py`. Please refer to the [Program Input](#program-input) section for input formats.


# Program input
## Input options
Two possibilities for input are provided:
1. **Using a macro file**: XML macro files (XML Version 1.0, UTF-8 encoding) can be provided as a command line argument, containing the necessary input parameters. Please see the example section below for an example macro. 
2. **Using the visual interface**: A visual interface is available using PyQt5, allowing for manual parameter input. Drag and drop is provided for file paths. This interface is called when no macro file is given as a program parameter. The creation of a macro file directly from the interface inputs is supported.
<details>
<summary>Visual input interface</summary>
[[/images/preInterface.jpeg]]
</details>
<details>
<summary>Project macro file</summary>   

```  xml
<?xml version='1.0' encoding='UTF-8'?>
<NUK-Macro>
  <global_amount type="metadata" amount="3"/>
  <branch type="branch">
    <element type="element" dummy_macro_file="path" seed_file="path or empty" output_location="path"/>
    <element type="element" split_amount="100" particle_amount="100000000"/>
    <element type="element" cores="5" ram="70000"/>
    <element type="element" dim_x="201" dim_y="201" dim_z="201"/>
    <element type="element" size_x="0.025" size_y="0.025" size_z="0.025"/>
  </branch>
</NUK-Macro>
```
</details>

## Input parameters - overview
As program input, following parameters need to be provided:
- **General parameters**: The location of the dummy macro file, the location of the output folder and optionally a seed file. 
- **Simulation metainformation**: The amount of simulation splits to perform and the amount of particles simulated per split.
- **Hardware resources**: The maximum amount of cores and RAM for the program to be used. 
- **Simulation dimensions**: The number of voxels in x, y and z dimensions of the simulation (as given in the macro file). 
- **Voxel dimensions**: The x, y and z dimension of a single voxel in the simulation (as given in the macro file).

## Input parameters - dummy macro 
Only a single macro (from now on called ’dummy macro’) has to be provided by the user. This can be any GATE macro, as long as it features the following placeholders, later to be replaced by the program’s given input:
1. `/gate/actor/dose3D/save \<DOSE_ACTOR\>`: The output location of the dose actor files will be set to the corresponding split subfolder, specified by user input.
2. `/gate/actor/stat/save \<STAT_ACTOR\>`: The location of the stat actor will be set to the corresponding split subfolder, specified by user input.
3. `/gate/random/setEngineSeed \<SEED\>`: The seed will be set to the entry with corresponding split index.
4. `/gate/application/setTotalNumberOfPrimaries \<NUMBER_OF_PARTICLES\>`: The amount of particles for this simulation, as specified by user input.
From this dummy macro, one macro per simulation split is created by replacing the placeholders with the given data, and stored in the macros directory. Pre-existing macros in this folder will be deleted.
> **Extending the actors**  
> All replacements are handled sequentially in `fileOperations.py`. Adding further actors only requires repeating the 5 lines starting from line 84.

<details>
<summary>Example dummy macro file</summary>

``` 
#========================================================================================
# Verbosity            
#========================================================================================
/gate/verbose Physic    1
/gate/verbose Cuts      1
/gate/verbose SD        0
/gate/verbose Actions   0
/gate/verbose Actor     1
/gate/verbose Step      0
/gate/verbose Error     1
/gate/verbose Warning   1
/gate/verbose Output    1
/gate/verbose Beam      1
/gate/verbose Volume    1
/gate/verbose Image     1
/gate/verbose Geometry  2
#/tracking/verbose 1

#========================================================================================
# Geometry             
#========================================================================================
# Material database
/gate/geometry/setMaterialDatabase data/GateMaterials.db
# Material database
/gate/world/geometry/setXLength 5500 um
/gate/world/geometry/setYLength 5500 um
/gate/world/geometry/setZLength 5500 um
/gate/world/setMaterial Air
/gate/world/vis/setVisible 1
/gate/world/vis/forceWireframe

# Box
/gate/world/daughters/name  waterbox
/gate/world/daughters/insert box
/gate/waterbox/setMaterial Water
/gate/waterbox/geometry/setXLength 5025 um
/gate/waterbox/geometry/setYLength 5025 um
/gate/waterbox/geometry/setZLength 5025 um
/gate/waterbox/placement/setTranslation 0 0 0 cm

/gate/geometry/rebuild # für vis

#========================================================================================
# PHYSICS              
#========================================================================================
# emstandard_opt3 is recommended for medical, space http://geant4.in2p3.fr/IMG/pdf_PhysicsLists.pdf
/gate/physics/addPhysicsList emstandard_opt3
/gate/physics/addProcess Decay
/gate/physics/addProcess RadioactiveDecay

/gate/physics/Gamma/SetCutInRegion      world 1 mm
/gate/physics/Electron/SetCutInRegion   world 1 mm
/gate/physics/Positron/SetCutInRegion   world 1 mm

/gate/physics/Gamma/SetCutInRegion      waterbox 0.001 mm
/gate/physics/Electron/SetCutInRegion   waterbox 0.001 mm
/gate/physics/Positron/SetCutInRegion   waterbox 0.001 mm

#========================================================================================
# DOSE ACTOR           
#========================================================================================
/gate/actor/addActor                     DoseActor  dose3D
/gate/actor/dose3D/save                  <DOSE_ACTOR>
/gate/actor/dose3D/attachTo    	         waterbox
/gate/actor/dose3D/stepHitType           random
/gate/actor/dose3D/setPosition           0 0 0 cm
/gate/actor/dose3D/setVoxelSize          25 25 25  um
/gate/actor/dose3D/setResolution         201 201 201 
/gate/actor/dose3D/saveEveryNSeconds     86400
/gate/actor/dose3D/enableEdep            true
/gate/actor/dose3D/enableUncertaintyEdep true
/gate/actor/dose3D/enableDose            true
/gate/actor/dose3D/enableUncertaintyDose true
/gate/actor/dose3D/enableNumberOfHits    true

/gate/actor/addActor               SimulationStatisticActor stat
/gate/actor/stat/save              <STAT_ACTOR>
/gate/actor/stat/saveEveryNSeconds 3600

#========================================================================================
# INITIALIZE           
#========================================================================================
/gate/run/initialize
/gate/physics/displayCuts

#========================================================================================
# SOURCE               
#========================================================================================
/gate/source/addSource Lu177Source 
/gate/source/Lu177Source/gps/particle ion
/gate/source/Lu177Source/gps/ion 71 177 0 0
/gate/source/Lu177Source/gps/angtype   iso
/gate/source/Lu177Source/setForcedUnstableFlag 	true
/gate/source/Lu177Source/gps/energytype Mono 
/gate/source/Lu177Source/gps/monoenergy 0. keV

/gate/source/Lu177Source/gps/type Volume
/gate/source/Lu177Source/gps/shape Sphere 
/gate/source/Lu177Source/gps/centre 0 0 0 cm
/gate/source/Lu177Source/gps/radius 15 um
/gate/source/Lu177Source/attachTo waterbox 

# To enable information output of source 
/gate/source/Lu177Source/dump 1

# Gives a list of all defined sources. In this example only 1 source
/gate/source/list

#========================================================================================
# START
#========================================================================================
/gate/random/setEngineSeed <SEED>
/gate/application/setTotalNumberOfPrimaries <NUMBER_OF_PARTICLES>
/gate/application/start
```  

</details>

## Input parameters - output folder
At the given output location, a folder with the specified output folder name is created, containing one subfolder per split result, one subfolder for the merged result and one subfolder for the individual macros. If this folder structure already exists at the given location (e.g. from a previous simulation), certain data will be overwritten without confirmation request during program execution. If more split-folders exist than necessary for the current simulation, they are ignored by the program logic.

## Input parameters - seed file (optional)
If a seed file (*.txt* recommended) is provided by the user and the amount of seeds given equals the amount of simulation splits, the given seeds will be used in the order they were listed in the seed file. Please specify one seed per line.  
If no seed file is specified, the required amount of seeds will be generated using a Mersenne Twister and stored in the file `.seeds.txt` (please note the leading `dot`), located in the `macros` subfolder of the output directory.

# Program behavior
Two options starting the parallel bash simulations are available: threads (default) and processes. No significant differences arose during testing. If a specific one is preferred, please adjust `main.py` line 90 accordingly.
To support different GATE setups, the simulation is called in a subprocess using a *bash* shell, facilitating sourcing of necessary files and custom routines such as calls into docker containers. In case *bash* is not available, please adjust the shell in `runGate_*.py` of your choice.
<details>
    <summary> Threads/processes code </summary>

```  python
# using threads (default)
manage_Gate_processes_m(arguments['output_location'], int(arguments['cores']), int(arguments['ram']))
# using processes
manage_Gate_processes_p(arguments['output_location'], int(arguments['cores']), int(arguments['ram']))
``` 
</details>

> **GATE call**  
> Please adjust the command string in the `runGate_*.py` of your choice at the marked location with the shell commands necessary to run GATE on your individual system!
> <details>
>     <summary> Current command string </summary>
> 
> ```  python
>     command = f"""
>     pwd >> {output_location}/{macro_file.stem}.log
>     source /home/alex/.bashrc
>     Gate {macro_file} >> {output_location}/{macro_file.stem}.log
>     """
> ``` 
> </details>



# Setups and edge cases
## Linux workstation
The project was written mainly for running a self-compiled version of GATE on a Linux workstation. For other platforms, some notes have been gathered:

## Computing on Clusters
Depending on the architecture of the cluster and the job scheduler used, it may or may not be possible for users to request exact amounts of RAM and CPU cores. While requesting fixed resources can lead to unused capacity on computing nodes, dynamic allocation requires detailed knowledge of both the simulation’s resource demands and scheduler-specific configuration.
It is possible to perform divide-and-conquer simulations on clusters using this project. The following recommendations apply:
- The creation of directories and macros can either be delegated to the job scheduler as part of the program or handled manually on the HPC system.
- As described in the section Computing with Docker, when using a dockerized version of GATE, resource usage must either be evaluated beforehand or the code must be adapted accordingly.
- The execution logic of the simulations themselves should be handled by the HPC.
- Merging can be performed either on the cluster or on a local workstation.

## Computing on Windows
It is recommended to self-compile GATE using WSL2. Using this setup, no further changes to the program were required during testing.
To use GATE within Docker, Windows requires Docker Desktop. The most stable configuration was found to be using the WSL2 backend and running the Docker container from within the WSL2 environment.
Please note the caveats described in the section Computing with Docker. Resource usage of the Docker container can be evaluated using `docker stats` or the Docker Desktop graphical interface.

## Computing with Docker
Running GATE’s Docker container for parallelization purposes inside the custom command executed by the program is generally supported. **However, automatic resource detection should be amended**. Instead, resources need to be evaluated manually beforehand, unless substantial changes to the resource-detection logic are made.
The reason for this limitation is that the program detects and later terminates the child process of the bash subshell. In the Docker case, this child process is the Docker container itself rather than the GATE process.
During testing, the following points were observed:
- Only absolute paths should be used, both in macro files and when running the Docker container.
- The bash subshell invoked by the program must be located in the directory that is mounted into the container.
- The GATE process inside the Docker container uses different amounts of RAM compared to a self-compiled setup. This difference can be either positive or negative, and discrepancies were also observed between Docker Desktop and Docker on Linux.
Example for a custom command to be executed by the bash subshell inside the program:
```bash
command = f"""
    cd /home/<path_to_dir_to_be_mounted>
    docker run -i --rm -v $pwd:/home/<path_to_dir_to_be_mounted> opengatecollaboration/gate {macro_file}
    """
```
## Short simulation times
Following the assumption that the main use case of the program consists of long-running simulations, wait times and fluctuation thresholds were chosen to accommodate extended initialization phases with a safety buffer. The simulation time of a single split should exceed 2 minutes.
To minimize the risk of corrupted return values or incorrect measurements, the program includes the following waiting periods:
- Waiting 5 seconds for each subprocess to spawn.
- Waiting 45 seconds during the first simulation for the GATE process to fully initialize in order to determine required resources.
- Waiting for stable resource usage during the first simulation.
If a simulation finishes before these steps complete, the program is likely to crash. In such cases, reducing the waiting times and/or replacing dynamic resource detection with hard-coded values are valid mitigation strategies.
