Be sure you login to a hpc3 or hib3 machine. 

Define environment: 

```
export PETSC_ARCH=deb8arch-linux2-c-openmpi
export PETSC_DIR=/scisoft/users/glass/Programs/deb8petsc-3.6.4
export SLEPC_DIR=/scisoft/users/glass/Programs/deb8slepc-3.6.3
```

start virtual environment: 

```
source /scisoft/XRayOptics/COMSYL/comsyl1env/bin/activate
```

Try a short test: 
```
mkdir calculations
python /scisoft/XRayOptics/COMSYL/comsyl/comsyl/calculateAutocorrelation.py /scisoft/XRayOptics/COMSYL/comsyl/comsyl/configurations/septest_cm_new_u18_2m_1h.json
```



