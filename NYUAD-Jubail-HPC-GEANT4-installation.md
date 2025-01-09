This guide explains how to install Geant4 on NYUAD Jubail high-performance computing (HPC) cluster.

# Connecting to HPC

```terminal
ssh your_id@jubail.abudhabi.nyu.edu;
cd /scratch/your_id;
```

# Installing xerces-c and for GDML support

Following the [GEANT4 GDML prerequisites](https://geant4-userdoc.web.cern.ch/UsersGuides/InstallationGuide/html/gettingstarted.html) we need to install Xerces-C++ >=3, and build it with netaccessor curl.

# Xerces-C.

From your directory:

```terminal
module load gcc cmake mpich expat;
mkdir geant4;
cd geant4;
wget https://dlcdn.apache.org//xerces/c/3/sources/xerces-c-3.3.0.tar.gz;
tar -xzf xerces-c-3.3.0.tar.gz;
cd xerces-c-3.3.0;
./configure --enable-netaccessor-curl;
mkdir build;
cd build;
ccmake ..
```

Change the cmake_install_prefix to /scratch/your_id/geant4/xerces-c-3.3.0/install. Then install. 

```terminal
make install
```

# Downloading GEANT4

```terminal
cd /scratch/your_id/;
wget https://gitlab.cern.ch/geant4/geant4/-/archive/v11.1.2/geant4-v11.1.2.tar.gz;
tar -xzf geant4-v11.1.2.tar.gz;
```

# Installing GEANT4

```terminal
cd geant4;
mkdir build;
mkdir install;
mv ../geant4-v11.1.2 ./geant4-v11.1.2;
cd build;
ccmake ../geant4-v11.1.2;
```

Enable the gdml option, change the install prefix to /scratch/your_id/geant4/install. Toggle advance mode.
Set the following to these:

```terminal
XercesC_INCLUDE_DIR              /scratch/your_id/geant4/xerces-c-3.3.0/install/include
XercesC_LIBRARY_RELEASE          /scratch/your_id/geant4/xerces-c-3.3.0/install/lib64/libxerces-c.so
```

Your screen should look something like this before you configure:

![Before configure](https://github.com/nyuad-astroparticle/tes-geant/blob/main/README_files/BeforeConfigure.png)

You should press ``c`` to configure. If it prompts you to exit press ``e``. Then configure untill you see ``generate`` option at the bottom of the screen. Generate by pressing ``g``. 

After this you can ``make`` using a separate screen, because the installation may take a while, especially on login nodes.

```terminal
screen
```

Regardles of using screen or not you proceed with:

```terminal
make -j20;
make install;
```

You can detach the screen after you started ``make`` by first pressing ``Ctrl A `` and then ``Ctrl D``. To check the installation you just go back to screen by ``screen`` again.

After your installation is done you need to source GEANT4 by:

```terminal
source /scratch/your_id/geant4/install/bin/geant4.sh
```

# Installing GEANT4 MPI (Message Passing Interaface)

Iff you have followed the guide you should do the following in order to insall MPI for GEANT4 to use multiprocessing on the HPC. You might need to input Xerces-c pathways again. 
```terminal
cd /scratch/your_ID/geant4;
mkdir g4mpi;
cd /scratch/your_ID/geant4/install/share/Geant4/examples/extended/parallel/MPI/source;
mkdir build;
cd build;
ccmake ..
```

![MPI](https://github.com/nyuad-astroparticle/tes-geant/blob/main/README_files/MPI.png)

In your ``ccmake`` change your ``CMAKE_INSTALL_PREFIX`` to:

```terminal
/scratch/your_ID/geant4/g4mpi
```

After this set your MPI variable:
```terminal
echo "export G4MPI_DIR=/scratch/your_ID/geant4/g4mpi/lib64/G4mpi-11.1.2" >> /home/your_ID/.bashrc;
source /home/your_ID/.bashrc;
```

Then:
```terminal
make;
make install
```
