Install COMSYL dependences
==========================


First some MPI tools. For Debian/Ubuntu: 

```
sudo apt-get install openmpi-bin
sudo apt-get install openmpi-common
sudo apt-get install openmpi-doc
sudo get-apt install libopenmpi-dev

```


COMSYL user the sparse eigensolver  slepc (http://slepc.upv.es/) based on petsc(https://www.mcs.anl.gov/petsc/).

Install slepc and set the environment: 
```
git clone -b maint https://bitbucket.org/petsc/petsc petsc
cd petsc
./configure --with-scalar-type=complex --with-debug=0

echo "Set PETSc environment variables! Maybe to .bashrc"
export PETSC_DIR=/users/srio/OASYS_VE/comsyl_srio/petsc
export PETSC_ARCH=arch-linux2-c-opt

```

It is very important to compile petsc with the SAME mpi implementation and version with which mpi4py is/will be compiled. It is very important to compile with complex scalars: --with-scalar-type=complex

I used for petsc configure:
```
./configure --with-cc=/usr/bin/mpicc.openmpi --with-mpi-f90=/usr/bin/mpif90.openmpi --with-mpiexec=/usr/bin/mpiexec.openmpi --with-cxx=/usr/bin/mpicxx.openmpi --with-scalar-type=complex --with-mpi-dir=/usr/lib/openmpi --with-debug=0 COPTFLAGS='-O3 -march=native -mtune=native' CXXOPTFLAGS='-O3 -march=native -mtune=native' FOPTFLAGS='-O3 -march=native -mtune=native'
```


Then install SLEPc
```
# Install SLEPc (see web)
# Configure SLEPc, it will read configure parameters from PETSc installation
export SLEPC_DIR=/users/srio/OASYS_VE/comsyl_srio/slepc-3.7.3
```

Now the Python stuff:

```
# Install numpy, scipy
# install Cython. See https://pypi.python.org/pypi/Cython/
# Install mpi4py
# Install srwlib

git clone https://bitbucket.org/petsc/petsc4py.git
cd petsc4py
git checkout maint
python setup.py build
pip install .


git clone https://bitbucket.org/slepc/slepc4py.git
cd slepc4py
python setup.py build
pip install .


```

And finally COMSYL:

```
# comsyl

git clone <site_under_construction> comsyl
cd comsyl/BeamlineComponents
git submodule update --init --recursive

```

