Here we test the new dev to enable open ISF in AGRIF zooms.

## COMPILATION
### 1) Clone the development branch
``` 
cd /data/users/diego.bruciaferri/NEMO/branch_5.0/
git clone https://forge.nemo-ocean.eu/nemo/nemo.git 799-enable-open-under-ice-shelves-cavities-in-agrif-zooms-nemo-part
```

### 2) Copying to the HPC

We transfer everything on the HPC since it is where we are going to test our developments.

```
rsync -avzP 799-enable-open-under-ice-shelves-cavities-in-agrif-zooms-nemo-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/branch_5.0_noagrif
rsync -avzP 799-enable-open-under-ice-shelves-cavities-in-agrif-zooms-nemo-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/branch_5.0_agrif
rsync -avzP 799-enable-open-under-ice-shelves-cavities-in-agrif-zooms-nemo-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/799_noagrif
rsync -avzP 799-enable-open-under-ice-shelves-cavities-in-agrif-zooms-nemo-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/799_agrif
```

### 3) Compile NEMO

`source ~/NEMO/load_hpc_modules_xios3_gnu.sh # note, I use XIOS3@rev2734`

#### a) no-AGRIF cases:
```
cd ~/NEMO/enmasse/799_noagrif/
git switch 799-enable-open-under-ice-shelves-cavities-in-agrif-zooms-nemo-part
# Download code for HPG tests and volume budget diagnostics
cd cfgs/WED025
curl -L https://github.com/oceandie/ENMASSE_3.3/archive/refs/heads/main.tar.gz | tar -xz --strip-components=1 ENMASSE_3.3-main/MY_SRC
cd ~/NEMO/enmasse/799_noagrif/
./makenemo -m EX_METO_Gnu -r WED025 -n WED025_isf_3d -j 8 --del_key 'key_vco_1d3d' --add_key 'key_vco_3d key_xios3 key_nosignedzero'

cd ~/NEMO/enmasse/branch_5.0_noagrif/
git checkout 8e1eea725f668b0900ceb0d7f1554e28de1d1c1b # commit from where 799 branched off
cp ~/NEMO/enmasse/799_noagrif/arch/UKMO/arch-EX_METO_Gnu.fcm arch/UKMO/
cp -r ~/NEMO/enmasse/799_noagrif/cfgs/WED025/MY_SRC cfgs/WED025
./makenemo -m EX_METO_Gnu -r WED025 -n WED025_isf_3d -j 8 --del_key 'key_vco_1d3d' --add_key 'key_vco_3d key_xios3 key_nosignedzero'
```

#### a) AGRIF cases:
```
cd ~/NEMO/enmasse/799_agrif/
git switch 799-enable-open-under-ice-shelves-cavities-in-agrif-zooms-nemo-part
# Download code for HPG tests and volume budget diagnostics
cd cfgs/WED025
curl -L https://github.com/oceandie/ENMASSE_3.3/archive/refs/heads/main.tar.gz | tar -xz --strip-components=1 ENMASSE_3.3-main/MY_SRC
cd ~/NEMO/enmasse/799_agrif/
sed '/WED025 OCE ICE/s/$/ NST/' cfgs/ref_cfgs.txt > cfgs/ref_cfgs.txt.tmp && mv cfgs/ref_cfgs.txt.tmp cfgs/ref_cfgs.txt
./makenemo -m EX_METO_Gnu -r WED025 -n WED025_agrif_3d -j 8 --del_key 'key_vco_1d3d key_isf' --add_key 'key_vco_3d key_xios3 key_nosignedzero key_agrif'
./makenemo -m EX_METO_Gnu -r WED025 -n WED025_isf_agrif_3d -j 8 --del_key 'key_vco_1d3d' --add_key 'key_vco_3d key_xios3 key_nosignedzero key_agrif'

cd ~/NEMO/enmasse/branch_5.0_agrif/
git checkout 8e1eea725f668b0900ceb0d7f1554e28de1d1c1b # commit from where 799 branched off
cp ~/NEMO/enmasse/799_agrif/arch/UKMO/arch-EX_METO_Gnu.fcm arch/UKMO/
cp -r ~/NEMO/enmasse/799_agrif/cfgs/WED025/MY_SRC cfgs/WED025
sed '/WED025 OCE ICE/s/$/ NST/' cfgs/ref_cfgs.txt > cfgs/ref_cfgs.txt.tmp && mv cfgs/ref_cfgs.txt.tmp cfgs/ref_cfgs.txt
./makenemo -m EX_METO_Gnu -r WED025 -n WED025_agrif_3d -j 8 --del_key 'key_vco_1d3d key_isf' --add_key 'key_vco_3d key_xios3 key_nosignedzero key_agrif'
```

## 2) EXPERIMENTS

### 2.1) WORKING ENVIRONMENT

```
WRK="${DATADIR}/WED025_exp/enmasse/wed025"; mkdir -p ${WRK}
HPG="${DATADIR}/WED025_exp/enmasse/hpge"; mkdir -p ${HPG}
DOM="${DATADIR}/DOMAINcfg_exp/WED025_enmasse"
```

NB: For all the experiments:

*) We copy in the work directory [bind_list.py](https://github.com/oceandie/ENMASSE_3.3/blob/main/bind_list.py);

*) We use [run_nemo.py](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_nemo.py) to generate `run_nemo.sh` that then is used as

```
qsub run_nemo.sh
```
*) We use [field_def_nemo-oce.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/field_def_nemo-oce.xml) and [file_def_nemo-oce.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/file_def_nemo-oce.xml) for having volume budget diagnostics.

### 2.2) GENERAL MODIFICATIONS

The following changes to `${DOM}/WED025_demonstrator_forcings/namelist_cfg` MUST be applied before running any of the numerical experiments:

*) River runoff time interpolation flag:  
```
!-----------------------------------------------------------------------  
&namsbc_rnf    !   runoffs                                              (ln_rnf =T)  
!-----------------------------------------------------------------------  
   ln_rnf_icb   = .true.   !  read iceberg flux  
   cn_dir      = './'      !  root directory for the runoff data location  
   !___________!_________________________!___________________!___________!_____________!________!___________!__________________!__________!_______________!  
   !           !  file name              ! frequency (hours) ! variable  ! time interp.!  clim  ! 'yearly'/ ! weights filename ! rotation ! land/sea mask !  
   !           !                         !  (if <0  months)  !   name    !   (logical) !  (T/F) ! 'monthly' !                  ! pairing  !    filename   !  
   sn_rnf      = 'WED025_runoff'         ,  -1               , 'runoff'  ,   .true.    , .true., 'yearly'  , ''               , ''       , ''  
   sn_i_rnf    = 'WED025_icb'            ,  -1               , 'icb_melt',   .true.    ,.false., 'yearly'  , ''               , ''       , ''  
/
```

*) Baroclinic time-step:
```
rn_Dt      = 2400.
nn_itend   =  1116 
``` 

*) Adaptive implicit vertical advection:
```
&namzdf                                                                                                 
ln_zad_Aimp = .true.
```

*) MPI decomposition
```
&nammpp
jpni = 4
jpnj = 5
```

### 2.4) REALISTIC EXPERIMENTS

Realistic experiments following [Mathiot & Hutchinson, 2022](https://zenodo.org/records/6817000) and [Gülk & Mathiot, 2025](https://github.com/bguelk/WED025_Demonstrator). The ENMASSE report considers only `ISF_c`, `AGRIF_r3b2_c`, `ISF_AGRIF_r1b3` and `ISF_AGRIF_r3b2`. Two further experiments, `ISF_d` and `AGRIF_r3b2_d`, were run here to confirm that existing functionality has not been broken.

| EXP NAME         | ISF | AGRIF | NEMO branch | Child's refinement factor | Child bathy/isf_draft | Aim of the test | Successfully tested |
| ---------------- | --- | ----- | ----------- | ------------------------- | --------------------- | --------------- | ------------------- |
| `ISF_c`          |  Y  |  N    |  branch_5   |           n.a.            |        n.a.           |    ISF control  |         n.a.        |
| `ISF_d`          |  Y  |  N    |  799        |           n.a.            |        n.a.           | against `ISF_c` (not breaking previous functionality) |         [x]         |
| `AGRIF_r3b2_c`   |  N  |  Y    |  branch_5   |             3             |   `nn_bathy = 2`      |   AGRIF control |         n.a.        |
| `AGRIF_r3b2_d`   |  N  |  Y    |  799        |             3             |   `nn_bathy = 2`      | against `AGRIF_r3b2_c` (not breaking previous functionality)     |   [x]           | 
| `ISF_AGRIF_r1b3` |  Y  |  Y    |  799        |             1             |   `nn_bathy = 3`      | against `ISF_c` (testing new functionality) |   [x]  | 
| `ISF_AGRIF_r3b2` |  Y  |  Y    |  799        |             3             |   `nn_bathy = 2`      | against `ISF_c` (testing new functionality) |   [x]  |


### EXP `ISF_c`
```
mkdir ${WRK}/isf_c
cd ${WRK}/isf_c

ln -s ${DOM}/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/isfmlt_par.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/WED025_demonstrator_forcings/*JRA* .
ln -s ${DOM}/WED025_demonstrator_forcings/WED025_* .
ln -s ${DOM}/isf_c/domain_cfg.nc .
ln -s ~/NEMO/enmasse/branch_5.0_noagrif/cfgs/WED025_isf_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/branch_5.0_noagrif/cfgs/WED025_isf_3d/EXP00/nemo .
ln -s ~/NEMO/enmasse/branch_5.0_noagrif/cfgs/WED025_isf_3d/EXP00/namelist_ice_* .
ln -s ~/NEMO/enmasse/branch_5.0_noagrif/cfgs/WED025_isf_3d/EXP00/namelist_ref .
```
We use [iodef.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef.xml) for xios3 in detached mode (removing the old one);

### EXP `ISF_d`
```
mkdir ${WRK}/isf_d
cd ${WRK}/isf_d

ln -s ${DOM}/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/isfmlt_par.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/WED025_demonstrator_forcings/*JRA* .
ln -s ${DOM}/WED025_demonstrator_forcings/WED025_* .
ln -s ${DOM}/isf_d/domain_cfg.nc .
ln -s ~/NEMO/enmasse/799_noagrif/cfgs/WED025_isf_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/799_noagrif/cfgs/WED025_isf_3d/EXP00/nemo .
ln -s ~/NEMO/enmasse/799_noagrif/cfgs/WED025_isf_3d/EXP00/namelist_ice_* .
ln -s ~/NEMO/enmasse/799_noagrif/cfgs/WED025_isf_3d/EXP00/namelist_ref .
```
We use [iodef.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef.xml) for xios3 in detached mode (removing the old one);

### EXP `AGRIF_r3b2_c`
```
mkdir ${WRK}/agrif_r3b2_c
cd ${WRK}/agrif_r3b2_c

ln -s ~/NEMO/enmasse/branch_5.0_agrif/cfgs/WED025_agrif_3d/EXP00/nemo .
```

PARENT ancillary files: 
```
ln -s ${DOM}/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/isfmlt_par.nc .
cp    ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/WED025_demonstrator_forcings/*JRA* .
ln -s ${DOM}/WED025_demonstrator_forcings/WED025_* .
ln -s ${DOM}/agrif_r3b2_c/domain_cfg.nc .
ln -s ~/NEMO/enmasse/branch_5.0_agrif/cfgs/WED025_agrif_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/branch_5.0_agrif/cfgs/WED025_agrif_3d/EXP00/namelist_ice_* .
ln -s ~/NEMO/enmasse/branch_5.0_agrif/cfgs/WED025_agrif_3d/EXP00/namelist_ref .
```

Modifications:

*) Switch off open ISF related physics and numerics in `namelis_cfg`:
```
ln_isf = .false.
ln_isfcav_mlt = .false.
ln_isfpar_mlt = .false.
ln_hpg_isf  = .false.
ln_hpg_sco  = .true.
```

CHILD ancillary files:

```
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/1_context_nemo.xml .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_weights_bi*_JRA.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/AGRIF_FixedGrids.in .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_WED025_icb_y* .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_WED025_runoff.nc .
ln -s ${DOM}/agrif_r3b2_c/1_domain_cfg.nc .
cp    namelist_cfg 1_namelist_cfg
ln -s namelist_ice_cfg 1_namelist_ice_cfg
ln -s namelist_ice_ref 1_namelist_ice_ref
ln -s namelist_ref 1_namelist_ref
```

Modifications:

*) In `1_namelis_cfg`:
```
# AGRIF
ln_agrif_2way   = .true.  !  activate two way nesting
ln_chk_bathy    = .true.  !  =T  check the parent bathymetry
ln_init_chfrpar = .true.
ln_spc_dyn      = .false. !  use 0 as special value for dynamics
ln_vert_remap   = .false. !  use vertical remapping

ln_tide         = .false.
ln_bdy          = .false.

ln_timing       = .false. 
```

We use [iodef_1.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef_1.xml) for xios3 in detached mode (removing the old one);

### EXP `AGRIF_r3b2_d`
```
mkdir ${WRK}/agrif_r3b2_d
cd ${WRK}/agrif_r3b2_d

ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/nemo .
```

PARENT ancillary files: 
```
ln -s ${DOM}/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/isfmlt_par.nc .
cp    ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/WED025_demonstrator_forcings/*JRA* .
ln -s ${DOM}/WED025_demonstrator_forcings/WED025_* .
ln -s ${DOM}/agrif_r3b2_d/domain_cfg.nc .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/namelist_ice_* .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/namelist_ref .
```

Modifications:

*) Switch off open ISF related physics and numerics in `namelis_cfg`:
```
ln_isf = .false.
ln_isfcav_mlt = .false.
ln_isfpar_mlt = .false.
ln_hpg_isf  = .false.
ln_hpg_sco  = .true.
```

CHILD ancillary files:

```
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/1_context_nemo.xml .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_weights_bi*_JRA.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/AGRIF_FixedGrids.in .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_WED025_icb_y* .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_WED025_runoff.nc .
ln -s ${DOM}/agrif_r3b2_d/1_domain_cfg.nc .
cp    namelist_cfg 1_namelist_cfg
ln -s namelist_ice_cfg 1_namelist_ice_cfg
ln -s namelist_ice_ref 1_namelist_ice_ref
ln -s namelist_ref 1_namelist_ref
```

Modifications:

*) In `1_namelis_cfg`:
```
# AGRIF
ln_agrif_2way   = .true.  !  activate two way nesting
ln_chk_bathy    = .true.  !  =T  check the parent bathymetry
ln_init_chfrpar = .true.
ln_spc_dyn      = .false. !  use 0 as special value for dynamics
ln_vert_remap   = .false. !  use vertical remapping

ln_tide         = .false.
ln_bdy          = .false.

ln_timing       = .false. 
```

We use [iodef_1.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef_1.xml) for xios3 in detached mode (removing the old one);

### EXP `ISF_AGRIF_r1b3`
```
mkdir ${WRK}/isf_agrif_r1b3
cd ${WRK}/isf_agrif_r1b3

ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/nemo .
```

PARENT ancillary files: 
```
ln -s ${DOM}/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/isfmlt_par.nc .
cp    ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/WED025_demonstrator_forcings/*JRA* .
ln -s ${DOM}/WED025_demonstrator_forcings/WED025_* .
ln -s ${DOM}/isf_agrif_r1b3/domain_cfg.nc .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/namelist_ice_* .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/namelist_ref .
```

CHILD ancillary files:

```
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/1_context_nemo.xml .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r1/1_chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r1/1_weights_bi*_JRA.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r1/AGRIF_FixedGrids.in .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r1/1_WED025_icb_y* .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r1/1_WED025_runoff.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r1/1_WED025_isfmlt_par.nc 1_isfmlt_par.nc
ln -s ${DOM}/isf_agrif_r1b3/1_domain_cfg.nc .
cp    namelist_cfg 1_namelist_cfg
ln -s namelist_ice_cfg 1_namelist_ice_cfg
ln -s namelist_ice_ref 1_namelist_ice_ref
ln -s namelist_ref 1_namelist_ref
```

Modifications:

*) In `1_namelis_cfg`:
```
# AGRIF
ln_agrif_2way   = .true.  !  activate two way nesting
ln_chk_bathy    = .true.  !  =T  check the parent bathymetry
ln_init_chfrpar = .true.
ln_spc_dyn      = .false. !  use 0 as special value for dynamics
ln_vert_remap   = .false. !  use vertical remapping

ln_tide         = .false.
ln_bdy          = .false.

ln_timing       = .false. 
```

We use [iodef_1.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef_1.xml) for xios3 in detached mode (removing the old one);

### EXP `ISF_AGRIF_r3b2`
```
mkdir ${WRK}/isf_agrif_r3b2
cd ${WRK}/isf_agrif_r3b2

ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/nemo .
```

PARENT ancillary files: 
```
ln -s ${DOM}/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s ${DOM}/WED025_demonstrator_forcings/isfmlt_par.nc .
cp    ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/WED025_demonstrator_forcings/*JRA* .
ln -s ${DOM}/WED025_demonstrator_forcings/WED025_* .
ln -s ${DOM}/isf_agrif_r3b2/domain_cfg.nc .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/namelist_ice_* .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/namelist_ref .
```

CHILD ancillary files:

```
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/1_context_nemo.xml .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_chlorophyll_WED025.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_weights_bi*_JRA.nc .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/AGRIF_FixedGrids.in .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_WED025_icb_y* .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/1_WED025_runoff.nc .
ln -s ${DOM}/isf_agrif_r3b2/1_domain_cfg.nc .
cp    namelist_cfg 1_namelist_cfg
ln -s namelist_ice_cfg 1_namelist_ice_cfg
ln -s namelist_ice_ref 1_namelist_ice_ref
ln -s namelist_ref 1_namelist_ref
```

Modifications:

*) In `1_namelis_cfg`:
```
# AGRIF
ln_agrif_2way   = .true.  !  activate two way nesting
ln_chk_bathy    = .true.  !  =T  check the parent bathymetry
ln_init_chfrpar = .true.
ln_spc_dyn      = .false. !  use 0 as special value for dynamics
ln_vert_remap   = .false. !  use vertical remapping

ln_tide         = .false.
ln_bdy          = .false.

ln_timing       = .false. 

# Switch off parameterised melting for ISF
ln_isfpar_mlt = .false.
```

We use [iodef_1.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef_1.xml) for xios3 in detached mode (removing the old one);

### 2.5) IDEALISED HORIZONTAL PRESSURE GRADIENT EXPERIMENTS

Idealised experiments to test for the horizontal pressure gradient (HPG) errors associated with the vertical discretisation of the ice draft, which also serves as a stability check on the algorithms implemented in this work. In the ENMASSE report, the `ISF_c` experiment is named jsut  `ISF`.

| EXP NAME         | ISF | AGRIF | NEMO branch | Child's refinement factor | Child bathy/isf_draft | Aim of the test | Successfully tested |
| ---------------- | --- | ----- | ----------- | ------------------------- | --------------------- | --------------- | ------------------- |
| `ISF_c`          |  Y  |  N    |  branch_5   |           n.a.            |        n.a.           | cntrl           |         [x]         | 
| `ISF_AGRIF_r1b3` |  Y  |  Y    |  799        |             1             |   `nn_bathy = 3`      | against `ISF` (testing new functionality) |   [x]   |
| `ISF_AGRIF_r3b3` |  Y  |  Y    |  799        |             3             |   `nn_bathy = 3`      | against `ISF` (testing new functionality) |   [x]   | 
| `ISF_AGRIF_r3b2` |  Y  |  Y    |  799        |             3             |   `nn_bathy = 2`      | against `ISF` (testing new functionality) |   [x]   |

### EXP `ISF_c`
```
mkdir ${HPG}/isf_c
cd ${HPG}/isf_c

cp ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/isf_c/domain_cfg.nc .
ln -s ~/NEMO/enmasse/branch_5.0_noagrif/cfgs/WED025_isf_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/branch_5.0_noagrif/cfgs/WED025_isf_3d/EXP00/nemo .
ln -s ~/NEMO/enmasse/branch_5.0_noagrif/cfgs/WED025_isf_3d/EXP00/namelist_ref .
```
Modifications:

*) Switch off any external forcing and activate idealised initial condition for a 10 days long simulation in `namelis_cfg`:
```
nn_itend =  396      !  last  time step (11 days)

ln_tsd_init = .false.

ln_usr      = .true. 
ln_blk      = .false.
nn_ice      = 0
ln_traqsr   = .false.
ln_rnf      = .false.

ln_isf = .true.
ln_isfcav_mlt = .false.
ln_isfpar_mlt = .false.
ln_hpg_isf  = .true.
ln_hpg_sco  = .false.

ln_tide     = .false.

ln_bdy         = .false.

ln_traldf_OFF   = .true.   !  No explicit diffusion  
```

We use [iodef.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef.xml) for xios3 in detached mode (removing the old one);

### EXP `AGRIF_r3b2_c`
```
mkdir ${HPG}/agrif_r3b2_c
cd ${HPG}/agrif_r3b2_c

ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/nemo .
```

PARENT ancillary files: 
```
cp    ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/agrif_r3b2_d/domain_cfg.nc .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/namelist_ice_* .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_agrif_3d/EXP00/namelist_ref .
```

Modifications:

*) Switch off ISF, any external forcing and activate idealised initial condition for a 10 days long simulation in `namelis_cfg`:
```
nn_itend =  396      !  last  time step (11 days)

ln_tsd_init = .false.

ln_usr      = .true. 
ln_blk      = .false.
nn_ice      = 0
ln_traqsr   = .false.
ln_rnf      = .false.

ln_isf = .false.
ln_isfcav_mlt = .false.
ln_isfpar_mlt = .false.
ln_hpg_isf  = .true.
ln_hpg_sco  = .false.

ln_tide     = .false.

ln_bdy         = .false.

ln_traldf_OFF   = .true.   !  No explicit diffusion  
```

CHILD ancillary files:

```
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/1_context_nemo.xml .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/AGRIF_FixedGrids.in .
ln -s ${DOM}/agrif_r3b2_d/1_domain_cfg.nc .
cp    namelist_cfg 1_namelist_cfg
ln -s namelist_ref 1_namelist_ref
```

Modifications:

*) In `1_namelis_cfg`:
```
# AGRIF
ln_agrif_2way   = .true.  !  activate two way nesting
ln_chk_bathy    = .true.  !  =T  check the parent bathymetry
ln_init_chfrpar = .true.
ln_spc_dyn      = .false. !  use 0 as special value for dynamics
ln_vert_remap   = .false. !  use vertical remapping

ln_timing       = .false. 
```

We use [iodef_1.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef_1.xml) for xios3 in detached mode (removing the old one);

### EXP `ISF_AGRIF_r1b3`
```
mkdir ${HPG}/isf_agrif_r1b3
cd ${HPG}/isf_agrif_r1b3

ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/nemo .
```

PARENT ancillary files: 
```
cp    ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/isf_agrif_r1b3/domain_cfg.nc .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/namelist_ref .
```

Modifications:

*) Switch off any external forcing and activate idealised initial condition for a 10 days long simulation in `namelis_cfg`:
```
nn_itend =  396      !  last  time step (11 days)

ln_tsd_init = .false.

ln_usr      = .true. 
ln_blk      = .false.
nn_ice      = 0
ln_traqsr   = .false.
ln_rnf      = .false.

ln_isf = .true.
ln_isfcav_mlt = .false.
ln_isfpar_mlt = .false.
ln_hpg_isf  = .true.
ln_hpg_sco  = .false.

ln_tide     = .false.

ln_bdy         = .false.

ln_traldf_OFF   = .true.   !  No explicit diffusion  
```

CHILD ancillary files:

```
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/1_context_nemo.xml .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r1/AGRIF_FixedGrids.in .
ln -s ${DOM}/isf_agrif_r1b3/1_domain_cfg.nc .
cp    namelist_cfg 1_namelist_cfg
ln -s namelist_ref 1_namelist_ref
```

Modifications:

*) In `1_namelis_cfg`:
```
# AGRIF
ln_agrif_2way   = .true.  !  activate two way nesting
ln_chk_bathy    = .true.  !  =T  check the parent bathymetry
ln_init_chfrpar = .true.
ln_spc_dyn      = .false. !  use 0 as special value for dynamics
ln_vert_remap   = .false. !  use vertical remapping
```

We use [iodef_1.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef_1.xml) for xios3 in detached mode (removing the old one);

### EXP `ISF_AGRIF_r3b2`
```
mkdir ${HPG}/isf_agrif_r3b2
cd ${HPG}/isf_agrif_r3b2

ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/nemo .
```

PARENT ancillary files: 
```
cp    ${DOM}/WED025_demonstrator_forcings/namelist_cfg .
ln -s ${DOM}/isf_agrif_r3b2/domain_cfg.nc .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/*.xml .
ln -s ~/NEMO/enmasse/799_agrif/cfgs/WED025_isf_agrif_3d/EXP00/namelist_ref .
```

Modifications:

*) Switch off any external forcing and activate idealised initial condition for a 10 days long simulation in `namelis_cfg`:
```
nn_itend =  396      !  last  time step (11 days)

ln_tsd_init = .false.

ln_usr      = .true. 
ln_blk      = .false.
nn_ice      = 0
ln_traqsr   = .false.
ln_rnf      = .false.

ln_isf = .true.
ln_isfcav_mlt = .false.
ln_isfpar_mlt = .false.
ln_hpg_isf  = .true.
ln_hpg_sco  = .false.

ln_tide     = .false.

ln_bdy         = .false.

ln_traldf_OFF   = .true.   !  No explicit diffusion  
```


CHILD ancillary files:

```
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/1_context_nemo.xml .
ln -s ${DOM}/WED025_agrif_demonstrator_ancils/r3/AGRIF_FixedGrids.in .
ln -s ${DOM}/isf_agrif_r3b2/1_domain_cfg.nc .
cp    namelist_cfg 1_namelist_cfg
ln -s namelist_ref 1_namelist_ref
```

Modifications:

*) In `1_namelis_cfg`:
```
# AGRIF
ln_agrif_2way   = .true.  !  activate two way nesting
ln_chk_bathy    = .true.  !  =T  check the parent bathymetry
ln_init_chfrpar = .true.
ln_spc_dyn      = .false. !  use 0 as special value for dynamics
ln_vert_remap   = .false. !  use vertical remapping
```

We use [iodef_1.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef_1.xml) for xios3 in detached mode (removing the old one);