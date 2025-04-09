![logo](https://github.com/gnomeCreative/HYBIRD/assets/15344978/4bc51b3d-d131-4907-b12f-2daea4688933)

# Compile and run HYBIRD
HYBRID can run either on a CPU or a GPU on a local machine. This guide explains how to compile both versions.
The preferred way to compile HYBIRD is thorugh a terminal, either Windows or Linux. However, HYBIRD comes with CMake functionality that allows to create compilation packages for IDEs, for example for Visual Studio.

The CPU version can also run via Cygwin, therefore with Unix compilers but on a Windows machine. For the GPU version this is not possible.

## Compiling and run the CPU Version
For compiling the CPU version, we recommend using a Linux-based terminal. On Windows, Cygwin is the preferred option, which can be downloaded [here](https://www.cygwin.com/).

Ensure that the following compilers (or their later versions) are installed:
* `gcc 12.4.0`
* `g++ 12.4.0`
* `gfortran 12.4.0`
* `cmake 3.30.0`
* `gdb 12.4.0`

The inexperienced user is directed to the official [Cywing webpage](https://www.cygwin.com/install.html) to install the required compilers.

Once the required dependencies are installed, follow these commands are require to compile the code:
``` bash
# Navigate to the target directory  
cd $(yourdirectory)  

# clone the repository and move to HYBIRD directory 
git clone https://github.com/gnomeCreative/HYBIRD.git
cd HYBIRD

# Switch to the last stable CPU branch
git checkout $(cpu_stable_branch)

# Create and enter the build directory  
mkdir -p build && cd build  

# Configure the build system (use Release mode for better performance)  
cmake .. -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release  

# Compile the project using available processor cores  
cmake --build . --parallel $(nproc) 

```

Once HYBIRD is compiled, it can be run via Cygwin terminal using the command:

`OMP_NUM_THREADS=4 ./hybird.exe -c $(configurationFileDirectory/configurationFileName.cfg) -d ./$(resultsDirectory) -n $(resultFolderName)`

## Compiling the GPU Version
The GPU version of the code requires the [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads). However, CUDA is not compatible with Cygwin, so the compilation must be performed using the Windows terminal.
Once the CUDA Toolkit is installed, follow these steps to compile the code:
``` bash
# Navigate to the target directory  
cd $(yourdirectory)  

# clone the repository and navigate to HYBIRD directory
git clone https://github.com/gnomeCreative/HYBIRD.git
cd HYBIRD

# Switch to stable GPU branch
git checkout cuda_freesurface

# Create and enter the build directory  
mkdir build
cd build

# Configure the build system
cmake .. -DCMAKE_CUDA_ARCHITECTURES="80;90"

# if CMake does not find CUDA compile, force CMake to detect CUDA by setting:
cmake .. -DCMAKE_CUDA_COMPILER="C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\<version>\bin\nvcc.exe"

# Compile the project using available processor cores  
cmake --build . --parallel $(nproc) 
```

Once HYBIRD is compiled, it can be run via Cygwin terminal (preferred to Windows terminal) using the command:

`./hybird.exe -c $(configurationFileDirectory/configurationFileName.cfg) -d ./$(resultsDirectory) -n $(resultFolderName)`

### Compiling and Running HYBRID GPU on Linux (via WSL)
If you are using Windows 10 (version 2004 and higher, Build 19041+) or Windows 11, you can compile and run HYBRID using the Windows Subsystem for Linux (WSL). WSL is the recommended method for running HYBRID on a GPU.
To set up WSL, open  Windows Terminal as an administrator and install WSL by using the command `wsl --install`. A complete description of WSL can be found at the [official website](https://learn.microsoft.com/en-us/windows/wsl/install).

Now WSL has been installed. However, the system needs to be prepared to install CUDA. To do so, first enable `sudo` on the local machine (navigate to Settings → System → For Developers, then activate sudo.).
Once sudo is enabled, follow these steps to install CUDA:

``` bash

# Update package lists and upgrade installed packages  
sudo apt update && sudo apt upgrade -y

# Check the Ubuntu version currently running  
lsb_release -a

# Install CUDA (For Ubuntu 20.04, replace "ubuntu2204" with "ubuntu2004" in the URL) 
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.0-1_all.deb
sudo dpkg -i cuda-keyring_1.0-1_all.deb
sudo apt update
sudo apt install -y cuda

# Install CUDA toolkit
sudo apt install nvidia-cuda-toolkit

# Verify the installed CUDA version  
nvcc --version
nvidia-smi

# Test if CUDA is working correctly in WSL2  
# If the output is "CUDA is working in WSL2!", the installation was successful 
cat <<EOF > test.cu
#include <iostream>
int main() {
    std::cout << "CUDA is working in WSL2!\n";
    return 0;
}
EOF

nvcc test.cu -o test
./test

# Install CMake
sudo apt update
sudo apt install -y cmake

# Verify CMake installation (Version 3.22 or higher is required)  
cmake --version

```

Once these preliminary steps are completed, you can build and run the code:

``` bash
# Navigate to the target directory  
# note that WSL is being used and the directory syntax change 
cd /mnt/c/$(yourdirectory)  

# clone the repository and navigate to HYBIRD directory
git clone https://github.com/gnomeCreative/HYBIRD.git
cd HYBIRD

# Switch to stable GPU branch
git checkout cuda_freesurface

# Create and enter the build directory  
mkdir build
cd build

# Configure the build system
cmake .. -DCMAKE_CUDA_ARCHITECTURES="80;90"

# Compile the project using available processor cores  
cmake --build . --parallel $(nproc)
```

Now that the code is compiled, you can run the analysis using the following command: 

`./hybird -c $(configurationFileDirectory/configurationFileName.cfg) -d ./$(resultsDirectory) -n $(resultFolderName)`

# Compiling and running HYBRID CPU on Stanage @ Sheffield University
Alternatively, HYBRID can be run on High-Performance Computing (HPC) systems, if available. The following section explains the procedure for compiling and running HYBRID on [Stanage](https://docs.hpc.shef.ac.uk/en/latest/stanage/index.html#gsc.tab=0), the University of Sheffield's HPC.
Compilation requires the Cygwin terminal. Open the terminal and execute the following commands:

``` bash
# Login to your account
ssh $(yourusername).$(hpcname).$(address)

# Navigate to the target directory  
cd $(yourdirectory) 

# load compilation modules
module load CMake
module load GCC/12.3.0

# clone the repository and move to HYBIRD directory 
git clone https://github.com/gnomeCreative/HYBIRD.git
cd HYBIRD

# Switch to the last stable CPU branch
git checkout $(cpu_stable_branch)

# Create the build directory and change into it
mkdir -p build && cd build

# Configure CMake from the command line passing configure-time options.
cmake .. -DCMAKE_BUILD_TYPE=Release

# Build the required targets, in this case all of them, using 8 threads.
cmake --build . --parallel 8

```

To run HYBIRD on an HPC system, a `jobfile.sh` is required. The typical `jobfile` template is the following:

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

# Compiling and running HYBRID GPU on Stanage @ Sheffield University
HYBRID can also be run in the GPU version on an HPC system. In this case, the Cygwin terminal is sufficient, as the software is neither compiled nor executed locally. To compile the code, follow these steps:

``` bash
# Login to your account
ssh $(yourusername).$(hpcname).$(address)

# check if CUDA nodes are available
sinfo --partition=gpu

# switch from login node to interactive GPU node (must for compilation)
# Get an A100 interactive job (if available request 1/4 node, otherwise it waits for one to become available)
srun --pty --partition=gpu --qos=gpu --gpus-per-node=1 --mem=80G --cpus-per-task=12 /bin/bash -i
# Alternatively, get an H100 interactive job (if available request 1/4 node, otherwise it waits for one to become available)
srun --pty --partition=gpu-h100 --qos=gpu --gpus-per-node=1 --mem=80G --cpus-per-task=12 /bin/bash -i

# load compilation modules
module load CMake
module load GCC/12.3.0
module load CUDA/12.4.0

# clone the repository and navigate to the software directory
git clone https://github.com/gnomeCreative/HYBIRD.git
cd HYBIRD

# Switch to stable GPU branch
git checkout cuda_freesurface

# Setup CMake build (80 denotes A100 support, 90 denotes H100 support)
mkdir build
cd build
cmake .. -DCMAKE_CUDA_ARCHITECTURES="80;90"

# Compile
cmake --build . --parallel 12

```

Once the code is compiled, similary to the CPU version, a `jobfile.sh` is required. The `jobfile` template for the GPU is the following:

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



## **Compilation**

The code can be compiled from scratch directly in the terminal by positioning into the main folder (where the file makefile is located) and typing:

`make clean`<br />
`make -j 1`

The number "1" can be substituted by the number of processors to be used by the compilation. The recommended number is 4. A larger one might give conflicts, which can be resolved by waiting for the compiler to stop and calling the make command again (compilation restarts from where it had stopped).

The compiler will then produce a subfolder called "dist", in the same folder where the makefile is located. Inside it, there will be some additional subfolders, which contain the main executable, which is called hybird.exe.

##  **Running the code locally**

![command_line](https://github.com/gnomeCreative/HYBIRD/assets/15344978/821122ff-5553-43ba-98ed-1569de0de1e9)<br />
_A sample command line_

On a local computer, the executable can be run by preparing a series of files and folders (see the tutorial section, Sec. Tutorials), and by executing the following command on the terminal:

`OMP_NUM_THREADS={n_p} ./hybird.exe -c path/to/config/file.cfg -d path/to/storage/folder -n simulation_name {other options}`

The number that substitutes n_p sets the number of processors that run the simulations. The options are described below:

* `-c path/to/config/file.cfg`: This is a compulsory option. Specifies the location of the configuration file, which can be of any extension (.cfg is used throughout this manual).
* `-d path/to/storage/folder`: Specifies the location of the directory where the results should be created. The directory needs to exist before the code starts running. Note that every simulation run will then create a subfolder within this directory.
* `-n simulation_name`: Specifies the name of the simulation. Eventually, this is the name of the subfolder created by the simulation. If the name is specified as -n time, then the subfolder will be named as a combination of the date and time of when the simulation starts.
* Other options: Any parameter set in the configuration file can be overwritten using the following pattern: `-{config_parameter} {value}` as an additional option in the command line. Particularly useful when a large set of simulations is run, because it cancels the need to have multiple configuration files.

## **Running the code on the HPC@POLITO cluster**

![winscp](https://github.com/gnomeCreative/HYBIRD/assets/15344978/99293338-8499-40ec-bf5c-ac2fece81180)<br />
_The interface of WinSCP_

On the cluster, the procedure is slightly different. First, to make things easier for those who are not used to working remotely with a terminal, it is recommended to download the software WinSCP. This software creates a graphical interface to manage files and folders on the cluster. When downloaded, open it and select "New Session". Fill in the form with your login data, selecting "legionlogin.polito.it" as the Host name, and fill in your cluster username and password. You can also save these credentials so that you do not have to type them again.

![winscp_login](https://github.com/gnomeCreative/HYBIRD/assets/15344978/3a3f35bd-3633-4139-9740-1666fb3fcd84)<br />
_The login interface necessary to create a new connection_

Once logged in, you will be able to see the files in your folder on the cluster and prepare the simulation environment there. The first thing is to copy the source code of HYBIRD to the cluster and compile the executable there. This is very important! The cluster will be able to run an executable only if it has been compiled there. An executable compiled on a local PC and copied to the cluster will not run.

In the cluster, it is not a good idea to run the code by issuing a command. Rather, it is necessary to prepare an additional file, a "job file", which can be created with any text editor. The extension is .sh, e.g. myjobfile1.sh. The job file contains the information necessary to run the code, in addition to the command line itself. It contains several options and is needed for the cluster to manage its use by multiple users efficiently. An example job file is provided in the manual folder.

![jobfile](https://github.com/gnomeCreative/HYBIRD/assets/15344978/ce7ec44b-07cc-43b6-8269-6c35e4a375aa)<br />
_A sample job file_

In the following, the options are described. All options need to be preceded by the keyword #SBATCH. Note that a header is present too: #!/bin/bash.

* `--job-name`: This is the job name that will appear in the cluster queue and will be useful to identify the simulation. It should be meaningful but also short, a maximum of 6 characters is recommended. It is a good idea to use the same name also for the results folder. In the example in Fig. jobfile, this name is d2. Note how this name appears overall four times in the job file. This is recommended to have consistent labelling of the simulation.
* `--mail-type`: "ALL" will ensure that every update on the simulation status will be emailed to the user. More options are available in the cluster manual.
* `--partition`: "global" is the correct option.
* --time: This is the maximum real simulation runtime, in hours:minutes. The maximum allowable by the cluster is 10 days, so a safe option is "240:00:00".
* `--nodes`: The number of nodes to be employed. HYBIRD is optimized for a single node, so "1" is the correct choice.
* `--mail-user`: This is the user email where all updates will be notified.
* `--ntasks-per-node`: This is the number of threads. It must be the same number as in the "OMP_NUM_THREAD" option declared below, so care must be taken that these two numbers coincide.
* `--mem-per-cpu`: The cluster requires declaring in advance the amount of memory required to run the simulation. This memory will be reserved by the queue manager. The amount needs to be estimated with a good level of precision. Simulations that use only a small part of the reserved memory will be killed, and simulations exceeding it risk slowing down unnecessarily. It is possible to estimate the memory required by running the simulation on a local machine and checking the memory consumption used by hybird.exe in the task manager. Note that in the job file the memory is specified per CPU. In the example in Fig. jobfile, 64 MB have been reserved per CPU, and 4 threads are used. The amount of memory effectively reserved is therefore 4 × 68 = 252 MB.
* `--output`: This is a file where the cluster will save the text output generated by HYBIRD. This is the output that, on a local simulation, would be displayed on the terminal.
* `--error`: This is a file where the cluster will save any error message.

The job file will also need to have a line that sets up the number of threads. This is `export OMP_NUM_THREADS=N` where N is the number of threads (4 in the example). Finally, the command line needs to be included in the end, with all relevant options (see previous section). It is not recommended here to use the option -n time to name the simulations with a timestamp. Always use a set name. Important: every option in the configuration file that includes a file path should be updated to make sense in the cluster folder. This includes the particle file, even if it is empty.

Once the job file is ready, the simulation folder should have the following elements:

* The executable hybird.exe
* The results folder
* A subfolder inside the results folder, named identically to the simulation name declared in the job file (d2 in the example).
* The configuration file
* The particles file(s)

Once this is ready, it is time to submit the job. Open a Cygwin terminal, and use the following command:

`ssh cluster_username@legionlogin.polito.it`

Substitute cluster_username with your personal username in the cluster, answer "yes" to the security question, and type your password when requested. If ssh is not recognized, this means that the Cygwin installation did not include it. This can be easily fixed by running the Cygwin installer, and choosing to include openssh in the installation.

Now you are using the terminal, and you are connected to the cluster. Navigate to the simulation folder, and type:

`sbatch jobfile_name.sh`

where `jobfile_name` should be substituted with the name of your job file. The job will then be queued, and will run as soon as the requested resources are available. You will receive an email when this happens. To check the status of the simulation, run:

`squeue -u cluster_username`

Substitute `cluster_username` with your personal username in the cluster. You will see a list of all submitted jobs, with their status. R means that a job is running, P means paused, S means suspended, etc. Note that a numerical ID is associated with every job. If you want to kill that job, run:

`scancel jobID`

and to cancel all jobs, run:

`scancel -u cluster_username`

When the job is finished, you will receive an email. Should the simulation fail, you can check what was wrong by looking inside the error file in the result folder. If you cannot find this file, probably the folder was not prepared properly before submitting the job file. A more comprehensive guide to this system is available at [https://slurm.schedmd.com/quickstart.html](https://slurm.schedmd.com/quickstart.html).
