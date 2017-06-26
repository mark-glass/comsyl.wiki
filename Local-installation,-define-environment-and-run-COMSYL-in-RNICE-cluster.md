### Install a local copy
Be sure you login to a hpc3 or hib3 machine. 
# better enter in oar
oarsub -I -l nodes=1/cpu=1/core=8,walltime=10:00:00 -p "host like 'hib3-%'"



If you want to install COMSYL locally in your account (recommended for running new systems) you can copy and run the following script:
```
cd ~
mkdir COMSYLD # I use "D" for development
cd COMSYLD
cp /scisoft/XRayOptics/COMSYLD/install_comsyl_using_virtual_environment.sh .







```

 
### Define environment

```
export PETSC_ARCH=deb8arch-linux2-c-openmpi
export PETSC_DIR=/scisoft/users/glass/Programs/deb8petsc-3.6.4
export SLEPC_DIR=/scisoft/users/glass/Programs/deb8slepc-3.6.3
```

start virtual environment: 

```
source /scisoft/XRayOptics/COMSYL/comsyl1env/bin/activate
```

### Try a short test
```
mkdir calculations
python /scisoft/XRayOptics/COMSYL/comsyl/comsyl/calculateAutocorrelation.py /scisoft/XRayOptics/COMSYL/comsyl/comsyl/configurations/septest_cm_new_u18_2m_1h.json
```

A number of configurations (input files) are in the directory: 
```
/scisoft/XRayOptics/COMSYL/comsyl/comsyl/configurations/
```
The results of the calculations (npy,npz files) can be found at: 
```
/scisoft/users/glass/Documents/sources/Orange-SRW/comsyl/calculations/
```

These files can be converted to h5 files for better use with OASYS.
The h5 files obtained from the conversion of the np files are at:
```
/scisoft/data/srio/COMSYL/CALCULATIONS
```

and the h5 files containing the modes up to 95% of total intensity are at:
```
/scisoft/data/srio/COMSYL/CALCULATIONS95
```



