# Run HYBIRD

Once HYBIRD is compiled, it can be run via terminal. A typical command line looks like this:

![command_line](https://github.com/gnomeCreative/HYBIRD/assets/15344978/821122ff-5553-43ba-98ed-1569de0de1e9)<br />
_A sample command line_

On a local computer, the executable created with the CPU version can be run by preparing a series of files and folders (see the tutorial section, Sec. Tutorials), and by executing the following command on the terminal:

`OMP_NUM_THREADS={n_p} ./hybird.exe -c path/to/config/file.cfg -d path/to/storage/folder -n simulation_name {other options}`

The number that substitutes n_p sets the number of processors that run the simulations. For the GPU version, this can be dropped. The other options are described below:

* `-c path/to/config/file.cfg`: This is a compulsory option. Specifies the location of the configuration file, which can be of any extension (.cfg is used throughout this manual).
* `-d path/to/storage/folder`: Specifies the location of the directory where the results should be created. The directory needs to exist before the code starts running. Note that every simulation run will then create a subfolder within this directory.
* `-n simulation_name`: Specifies the name of the simulation. Eventually, this is the name of the subfolder created by the simulation. If the name is specified as -n time, then the subfolder will be named as a combination of the date and time of when the simulation starts.
* Other options: Any parameter set in the configuration file can be overwritten using the following pattern: `-{config_parameter} {value}` as an additional option in the command line. Particularly useful when a large set of simulations is run, because it cancels the need to have multiple configuration files.

# Running HYBRID CPU on Stanage @ Sheffield University

To run HYBIRD on an HPC system, a `jobfile.sh` is required. The typical `jobfile` template for the CPU version is the following:

``` bash

#!/bin/bash
#SBATCH --job-name=SImulation name         # name of the simulation
#SBATCH --nodes=1                          # number of computers (nodes) to be used
#SBATCH --ntasks-per-node=1                # number of tasks per node
#SBATCH --ntasks=1                         # number of taks
#SBATCH --cpus-per-task=4                  # number of cores (must match export OMP_NUM_THREADS=$(threadsnumber))
#SBATCH --mem=20G                          # RAM to be allocated per node
#SBATCH --output=./results/output.txt      # text file for the output
#SBATCH --error=./results/error.txt        # text file for errors
#SBATCH --time=96:00:00                    # timeout of the simulation
#SBATCH --mail-user=$(email)               # email with HPC update (queue time, begin, and end simulation)
#SBATCH --mail-type=ALL                    # number of email alert regarding the simulation

# load modules
load CMake
module load GCC/12.3.0

# run HYBIRD
export OMP_NUM_THREADS=4
./hybird -c $(configurationFileDirectory/configurationFileName.cfg) -d ./$(resultsDirectory) -n $(resultFolderName)`

```

# Running HYBRID GPU on Stanage @ Sheffield University

Similarly to the CPU version, a `jobfile.sh` is required. A `jobfile` template for the GPU is the following:

``` bash
#!/bin/bash
#SBATCH --partition=gpu-h100     # H100 GPU Partition (same performance as A100 for HYBIRD, probably less busy)
#SBATCH --qos=gpu
#SBATCH --gres=gpu:1             # 1 GPU, quarter of a node
#SBATCH --mem=80G                # 80GB RAM, quarter of a node
#SBATCH --cpus-per-task=12       # 12 cores, quarter of a node
#SBATCH --time=0-01:00           # time (DD-HH:MM) CONFIGURE ME AS EXPECTED
#SBATCH --job-name=HYBIRD-test   # name of the simulation

# Load same modules as used to compile HYBIRD
module load CMake
module load GCC/12.3.0
module load CUDA/12.4.0

# Run HYBIRD
./hybird -c $(configurationFileDirectory/configurationFileName.cfg) -d ./$(resultsDirectory) -n $(resultFolderName)`
``` 
