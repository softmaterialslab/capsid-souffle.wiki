##  Linux (tested on Redhat, Arch, and Ubuntu 18)
Currently, the code is only configured to run on Linux or Linux subsystems. If you have a Windows machine you can find instructions to setup a Linux emulator [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
* First, git clone the project: `git clone https://github.com/softmaterialslab/capsid-souffle.git`
* Then, load the required modules; boost, gsl and openmpi: `module load gsl && module load openmpi/3.0.1 && module load boost/1_67_0`
* Also make sure to export OMP_NUM_THREADS environment variable with maximum threads available in your CPU: `export OMP_NUM_THREADS=16`
* Next, go to the root directory: `make local-install`
* Next, go to the bin directory: `cd bin`
* Next, run the job: `time mpirun -np 1 -N 16 ./capsid-souffle -f trimer_MVM -S 20 -T 1000000 -s 500 -b 500 -C 520 -c 1000 -E 1.9`
* All outputs from the simulation will be stored in the bin folder when the simulation is completed.
* Check and compare files (ex: energy.out) inside the `bin/outfiles` directory; model.parameters.out contains info on the system.
* If you want to clean everything and create a new build, use: `make clean`
* If you want to clean the output data for a new run, use: `make dataclean`

## Cluster (Tested on Bigred II, Bigred 3, Karst)
* First, git clone the project: `git clone https://github.com/softmaterialslab/capsid-souffle.git`
* Then, load the required modules: boost, gsl and gnu computing environment
⋅⋅* These modules are installed for you in `src/Makefile`, currently configured for BigRed3 supercomputer: `module swap PrgEnv-intel/6.0.5 PrgEnv-gnu && module load boost/gnu && module load gsl`
* Next, go to the root directory: `cd capsid-souffle`
* Then, install the project: `make cluster-install`
* Submit an individual job: `make cluster-submit`
* Use `./parameter_sweep.sh` to submit multiple jobs sweeping over a parameter
* All outputs from the simulation will be stored in the bin folder when the simulation is completed.
* Check and compare files (ex: energy.out) inside the `bin/outfiles` directory; model.parameters.out contains info on the system.
* If you want to clean everything and create a new build, use: `make clean`
* If you want to clean the output data for a new run, use: `make dataclean`

## Input parameters
Input parameters are taken by boost. Below are the adjustable parameters and their default values
| Option        | Flag          | Default  | Notes |
| ------------- |:-------------:| :-----:| :------|
| engine selection         | -D | m        | molecular dynamics - select 'b' for overdamped langevin|
| filename                 | -f | 41part_c |
| capsomere conc. (microM) | -C | 200.0    |
| salt conc. (mM)          | -c | 500.0    |
| stretching constant (kBT)| -s | 50.0     |
| bending constant (kBT)   | -b | 20.0     |
| computation steps        | -T | 2500     | simulation time = computation steps X timestep |
| timestep (LJ-units)      | -t | 0.004    |
| number of subunits       | -S | 64       |
| temperature (K)          | -K | 298      |
| nose hoover chain length | -q | 5        | to turn off thermostat, set to 1 |
| electrostatic cut-off coefficient | -e | 12  | to turn off electrostatic cut-off, set to 0 |
| friction coefficient (LJ-units)   | -r | 1.0 |
| lennard jones attractive E (kBT)  | -E | 2.0 |
| Restart file bool        | -R | true     | set to 'false' to bypass all restart files |
| neighborlist build frequency      | -B | 20  |
| neighborlist cut-off     | -L | 10.0     |
| cluster bool             | -X | false    | set to 'true' to initialize from preformed clusters |
| verbose                  | -v | 
| help                     | -h | 

### Input files
* 41part_c -- this is a rhombic dodecahedron subunit (41part has no charge, 41part_cu has a uniform charge pattern)
* 43part_* -- these files are test files for dimeric T=1 and T3/T4 HBV systems
* 51part_c -- this is an HBV-like subunit that assembles hexamer sheets
* trimer_MVM -- this is an MVM subunit
* xyz_T4 -- this is a cluster file for HBV T3 assembly

### Output files
* model.parameters.out -- contains summary of input parameters in reduced and SI units
* energy.out -- contains itemized energies of potenials within the system
* ovito.lammpstrj -- movie trajectory file in lammps format. Can be viewed with [ovito ](https://www.ovito.org/)
* analysis.ms -- contains weighted mass spectrum at equilibrium, each column is one cluster-size
* analysis.gr, info.gr -- unnormalized g(r) for center-of-mass of subunits, system information for normalization
* input.GEN.out -- initial lattice of subunits (for debugging)
* list_initial_velocities.out -- initial velocities (for debugging)
* restart_X.out -- positions and velocities saved at timestep X, code automatically starts from latest restart file if it is in `bin/outfiles` at simulation start
* analysis.rdat -- contains R-value for simulation and standard deviation of the total energy


