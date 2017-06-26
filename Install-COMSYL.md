# Install COMSYL dependences


These instructions work for Debian and Ubuntu Linux systems. 

## System-wide dependencies
Before starting make sure that your system has installed: 
* python3
* virtualenv

and also these mpi tools:
* openmpi-bin
* openmpi-common
* openmpi-doc
* libopenmpi-dev

Hints: 
* To install a package (ex. openmpi-bin):

    ```sudo apt-get install openmpi-bin```
* To check is the paclage openmpi-bin is installed:

    ```dpkg -l |grep openmpi-bin```
* To see where the openmpi-bin package is installed:

    ```dpkg -S openmpi-bin```
* To see details of the openmpi-bin package:

    ```dpkg -s openmpi-bin```

For installing all MPI packages: 

```
sudo apt-get install openmpi-bin
sudo apt-get install openmpi-common
sudo apt-get install openmpi-doc
sudo get-apt install libopenmpi-dev

```

## Installation of PETSc and SLEPc

COMSYL user the sparse eigensolver  slepc (http://slepc.upv.es/) based on petsc(https://www.mcs.anl.gov/petsc/).




### Install PETSc 

It is very important to compile petsc with the SAME mpi implementation and version with which mpi4py is/will be compiled. It is very important to compile with complex scalars: --with-scalar-type=complex

Install slepc and set the environment: 
```
git clone -b maint https://bitbucket.org/petsc/petsc petsc
cd petsc

echo "Set PETSc environment variables! Maybe to .bashrc"
export PETSC_DIR=`pwd`
export PETSC_ARCH=arch-linux2-c-opt
# ./configure --with-scalar-type=complex --with-debug=0
# I used:
./configure --with-cc=/usr/bin/mpicc.openmpi --with-mpi-f90=/usr/bin/mpif90.openmpi --with-mpiexec=/usr/bin/mpiexec.openmpi --with-cxx=/usr/bin/mpicxx.openmpi --with-scalar-type=complex --with-mpi-dir=/usr/lib/openmpi --with-debug=0 COPTFLAGS='-O3 -march=native -mtune=native' CXXOPTFLAGS='-O3 -march=native -mtune=native' FOPTFLAGS='-O3 -march=native -mtune=native'
```

### Install SLEPc 
Download tar file http://slepc.upv.es/download/download.php?filename=slepc-3.7.3.tar.gz and:
```
tar xvfz slepc-3.7.3.tar.gz
mv slepc-3.7.3 slepc
cd slepc
export SLEPC_DIR=`pwd`
# Configure SLEPc, it will read configure parameters from PETSc installation
python2 ./configure
# copy the command in the last line. For me: 
make SLEPC_DIR=$PWD PETSC_DIR=/scisoft/XRayOptics/COMSYL/petsc PETSC_ARCH=arch-linux2-c-opt
```

## Install Python packages

You may want to do it in a virtual environment:

```
#
# step 0: create and start python3 virtual environment
#

virtualenv -p python3 --system-site-packages comsyl1env
source comsyl1env/bin/activate
```

### Install basic dependencies
```
#
# Upgrade tools
#
python -m pip install --upgrade pip
# pip install --upgrade setuptools
# pip install --upgrade wheel

#
# install basic dependencies
#
echo "Installing numpy"
pip install numpy
echo "Installing scipy"
pip install scipy
# install Cython. See https://pypi.python.org/pypi/Cython/
pip install Cython
# Install mpi4py
pip install mpi4py 
```

### Install SRW
```
#
# install SRW
#

# see https://github.com/srio/oasys-installation-scripts/blob/master/Developers/install_srw_from_github.sh
curl -O https://raw.githubusercontent.com/srio/oasys-installation-scripts/master/Developers/install_srw_from_github.sh
sed -i -e "s/oasys1env/comsyl1env/" install_srw_from_github.sh
chmod +x install_srw_from_github.sh
#test
python -c 'import srwlib'
```

### install petsc4py and slepc4py
```
# install petsc4py
git clone https://bitbucket.org/petsc/petsc4py.git
cd petsc4py
git checkout maint
python setup.py build
pip install .
cd ..
```
if problems, install directly the version we used (3.6.0):

```
# install petsc4py
tar xvf petsc4py-3.6.0.tar.gz
mv petsc4py-3.6.0/ petsc4py
cd petsc4py
python setup.py build
pip install .
cd ..
```

```
# install slepc4py
git clone https://bitbucket.org/slepc/slepc4py.git
cd slepc4py
python setup.py build
pip install .
cd ..
```
Again, if problems, install directly the version we used (3.6.0):
```
# install slepc4py
tar xvfz slepc4py-3.6.0.tar.gz
mv slepc4py-3.6.0 slepc4py 
cd slepc4py
python setup.py build
pip install .
cd ..
```

## install srxraylib and syned:
```
git clone https://github.com/lucarebuffi/srxraylib
cd srxraylib
python setup.py build
pip install -e . --no-binary :all: # if fails use instead:  python setup.py develop 
cd ..

```

```
git clone https://github.com/lucarebuffi/syned
cd syned
python setup.py build
pip install -e . --no-binary :all: # if fails use instead:  python setup.py develop 
cd ..

```



## finally install COMSYL:

```
# comsyl
git clone https://github.com/mark-glass/comsyl
cd comsyl
git checkout syned
python setup.py build
python setup.py develop
cd ..

```

Simple test: 
```
# simple test
cd comsyl/comsyl
mkdir calculations
python calculateAutocorrelation.py configurations/septest_cm_new_u18_2m_1h.json

#mpirun -n 4 python `pwd`/comsyl/comsyl/calculateAutocorrelation.py `pwd`/comsyl/comsyl/configurations/new_u18_2m_1h.json
```

```

