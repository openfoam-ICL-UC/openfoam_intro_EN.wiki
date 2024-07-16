## Tutorial: Post-Processing Results with ParaView and functionObjects

In this tutorial, you will learn how to use ParaView to post-process simulation results obtained with OpenFOAM. These skills will be transferable to any object that can be saved in .VTK format. Additionally, you will learn basic principles to improve the quality of your illustrations. To post-process a simulation case, you need results to post-process. These results will be those obtained during Day 1 for the 3-D heat convection in an unsteady state in a circular pipe.

#### 1. Running the tubeConv_grande Case

First, make sure you have the repository on your Linux system, Windows Subsystem for Linux, or Docker. To do this:

* If you have GitHub, go to the repository's main page, click the green "code" button, and clone the repository with the command `git clone [repository link]`.
* If you don't have GitHub, go to the same page, click the green button, and then select "Download as .zip". This will download a compressed file with the repository's contents. Once the download is complete, extract the contents of the repository, which will likely create a folder. Inside that folder, you will find another folder with the repository's content. Now you need to move the contents of that folder to the default directory that opens in Windows Subsystem for Linux.
* To find the default directory, open WSL and type `pwd`. This will print the path to your default Linux folder.
* Move the repository folder to the default Linux folder. To do this, click on the file explorer, then click on the "Linux" or "Ubuntu" drive in the left sidebar, which should appear with a penguin icon. This will open the Linux root folder, and from there you can navigate to the default Linux folder. Once you find that folder, copy and paste the repository folder into it.

If you participated in session 1.2 of the workshop, you have probably already done these steps.

To verify that the repository copy was successful, open WSL and enter the command `ls`. The `openfoam_intro_ES-main` or `openfoam_intro_ES` folder should appear. Navigate to that directory using the `cd` command, which allows you to change directories:

`cd openfoam_intro_EN`


Once in the directory, access the openfoam workspace, navigate to the `tubeConv` directory, and generate the mesh using the following commands:

```
openfoam2406
cd cases/Day-1/Part_1.2_tubeConv
blockMesh
```
To run the simulation, you have two options. The first is to run the solver and save the simulation output text with the following command:

`buoyantBoussinesqPimpleFoam > b.log &`

The second option is the "standard" way to run OpenFOAM cases. This involves converting the `Allrun` file into an executable and then running it. A file is executable if it appears in green when you type `ls`. If it appears in white or you have doubts, you can convert the `Allrun` file into an executable and run it with the following commands:

```
chmod +x Allrun
./Allrun
```

You can examine the contents of the `Allrun` script. You will note that a `decomposePar` statement is present. This decomposes the domain in $np$ processors. The dictionary that controls and configures the decomposition can be found in `system/decomposeParDict`. We left a default number of 4 processors, as most laptops nowadays have 4 processors. The decomposition occurs in the axial direction. The idea of the domain decomposition is to accelerate the simulation, having each processors to work only in a fraction of the original domain. This can accelerate convergence in each core, however, there is an additional simulation time to coordinate all processors traditionally known as intercommunication overhead. This tend to be an issue in complex domains or a very large number of processors.


The simulation will run for 60-120 seconds. Once the simulation is finished, the solution will be stored in 24 time steps, ranging from 0.5 to 12 seconds spaced by 0.1 seconds. To post-process the solution, you need to create an empty `foam.foam` file:

`touch foam.foam`

