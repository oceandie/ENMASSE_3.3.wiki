## COMPILATION
### 1) Clone the development branch
``` 
cd /data/users/diego.bruciaferri/NEMO/main/
git clone https://forge.nemo-ocean.eu/nemo/nemo.git 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part
```

### 2) Copying to the HPC

We transfer everything on the HPC since it is where we are going to test our developments.

```
rsync -avzP 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/main_noagrif
rsync -avzP 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/main_agrif
rsync -avzP 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/795_noagrif
rsync -avzP 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part/ exab:/home/users/diego.bruciaferri/NEMO/enmasse/795_agrif
```

### 3) Compile DOMAINcfg tool

`source ~/NEMO/load_hpc_modules_xios3.sh # N.B: I use XIOS3@rev2734`

#### a) NO-AGRIF cases:
```
cd ~/NEMO/enmasse/795_noagrif/tools
git switch 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part
./maketools -n DOMAINcfg -m EX_METO

cd ~/NEMO/enmasse/main_noagrif/tools
cp ~/NEMO/enmasse/795_noagrif/arch/UKMO/arch-EX_METO.fcm ../arch/UKMO/
./maketools -n DOMAINcfg -m EX_METO
```

#### b) AGRIF cases:
```
cd ~/NEMO/enmasse/795_agrif/tools
git switch 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part
Add `key_agrif` to `DOMAINcfg/cpp_DOMAINcfg.fcm`.
./maketools -n DOMAINcfg -m EX_METO

cd ~/NEMO/enmasse/main_agrif/tools
cp ~/NEMO/enmasse/795_agrif/arch/UKMO/arch-EX_METO.fcm ../arch/UKMO/
Add `key_agrif` to `DOMAINcfg/cpp_DOMAINcfg.fcm`.
./maketools -n DOMAINcfg -m EX_METO
```

## DOMCFG TESTS

### 1) Working dir:
a) `WRK="$DATADIR/DOMAINcfg_exp/WED025_enmasse"; mkdir -p ${WRK}; cd ${WRK}`

b) Download the `WED025_demonstrator_forcings.tar.zip` data from https://zenodo.org/records/6817000 into `${WRK}`. Then
```
unzip -p WED025_demonstrator_forcings.tar.zip | tar -xf -
```

c) Download the `WED025_agrif_demonstrator_ancils.tar.zip` data from https://zenodo.org/records/22708834 into `${WRK}`. Then
```
unzip -p WED025_agrif_demonstrator_ancils.tar.zip | tar -xf -
```

d) Modify `${WRK}/WED025_demonstrator_forcings/namelist_cfg_dom` to adapt

 *) Dimensions of the configuration and depth convention for T-levels (in theory needed only for AGRIF case, but in this way we are consistent):
```
!-----------------------------------------------------------------------  
&namcfg ! parameters of the configuration  
!-----------------------------------------------------------------------  
ln_dept_mid = .true.
jpidta = 322 ! 1st lateral dimension ( >= jpi )  
jpjdta = 328 ! 2nd " " ( >= jpj )  
jpkdta = 75 ! number of levels ( >= jpk )  
Ni0glo = 322 ! 1st dimension of global domain --> i =jpidta  
Nj0glo = 328 ! 2nd - - --> j =jpjdta  
jpkglo = 75  
```
 *) Minimum thickness of the ice shelf draft and water column thickness

```
!-----------------------------------------------------------------------  
&namzgr_isf ! isf cavity geometry definition (default: OFF)  
!-----------------------------------------------------------------------  
rn_isfdep_min = 20. ! minimum isf draft tickness (if lower, isf draft set to this value)  
rn_glhw_min = 0.01 ! minimum water column thickness to define the grounding line  
```

### 2) List of experiments

| EXP NAME       | ISF | AGRIF | NEMO branch | Child's refinement factor | Child bathy/isf_draft | Aim of the test                                     | Succesfully tested |
| -------------- | --- | ----- | ----------- | ------------------------- | --------------------- | --------------------------------------------------- | ------ |
| `ISF_c`          |  Y  |  N    |     main    |           n.a.            |         n.a.          | ISF control                                         |   n.a.  |
| `ISF_d`          |  Y  |  N    |     795     |           n.a.            |         n.a.          | against `ISF_c` (not breaking previous functionality) |   [x] |
| `AGRIF_r3b2_c`   |  N  |  Y    |     main    |            3              |     `nn_bathy = 2`    | AGRIF control                                       |   n.a.  |
| `AGRIF_r3b2_d`   |  N  |  Y    |     795     |            3              |     `nn_bathy = 2`    | against `AGRIF_r3b2_c` (not breaking previous functionality) |   [x]  |
| `ISF_AGRIF_r1b3` |  Y  |  Y    |     795     |            1              |     `nn_bathy = 3`    | against `ISF_c` (testing new functionality)           |   [x]  |
| `ISF_AGRIF_r3b3` |  Y  |  Y    |     795     |            3              |     `nn_bathy = 3`    | against `ISF_c` (testing new functionality)           |   [x]  |
| `ISF_AGRIF_r3b2` |  Y  |  Y    |     795     |            3              |     `nn_bathy = 2`    | against `ISF_c` (testing new functionality)           |   [x]  |

To launch the exp, I use [run_domcfg.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_domcfg.sh).

### 3) Setting up the experiments

#### a) ISF_c
```
mkdir ${WRK}/isf_c
cd ${WRK}/isf_c
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
ln -s ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s ~/NEMO/enmasse/main_noagrif/tools/DOMAINcfg/namelist_ref .
ln -s ~/NEMO/enmasse/main_noagrif/tools/DOMAINcfg/make_domain_cfg.exe .

qsub run_domcfg.sh
```

#### b) ISF_d
```
mkdir ${WRK}/isf_d
cd ${WRK}/isf_d
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
ln -s ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s ~/NEMO/enmasse/795_noagrif/tools/DOMAINcfg/namelist_ref .
ln -s ~/NEMO/enmasse/795_noagrif/tools/DOMAINcfg/make_domain_cfg.exe .

qsub run_domcfg.sh
```

#### c) AGRIF_r3b2_c
```
mkdir ${WRK}/agrif_r3b2_c
cd ${WRK}/agrif_r3b2_c
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s ../WED025_agrif_demonstrator_ancils/1_bathy_meter_WED025.r3.nc 1_bathy_meter.nc
ln -s ../WED025_agrif_demonstrator_ancils/1_coordinates_WED025.r3.nc 1_coordinates.nc
ln -s  ~/NEMO/enmasse/main_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/enmasse/main_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/enmasse/main_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/enmasse/main_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```
We then modify the following variables 

##### `namelist_cfg`:
```
&namdom
cn_bath = 'Bathymetry'

&namzgr
ln_isfcav = .false.
```

##### `1_namelist_cfg`:
```
&namcfg
ln_dept_mid = .true.
cp_cfg      = "WED" 
jp_cfg      = 12   
jpidta      = 188
jpjdta      = 248
jpkdta      = 75   
Ni0glo      = 188
Nj0glo      = 248
jpkglo      = 75
jperio      = 0   
ln_use_jattr = .false.  
ln_domclo = .false.     

&namagrif
ln_remove_closedseas = .false.
```

##### `AGRIF_FixedGrids.in`
```
1
70 130 140 220 3 3 3
0
```

#### d) AGRIF_r3b2_d
```
mkdir ${WRK}/agrif_r3b2_d
cd ${WRK}/agrif_r3b2_d
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s ../WED025_agrif_demonstrator_ancils/1_bathy_meter_WED025.r3.nc 1_bathy_meter.nc
ln -s ../WED025_agrif_demonstrator_ancils/1_coordinates_WED025.r3.nc 1_coordinates.nc
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```
We then modify the following variables 

##### `namelist_cfg`:
```
&namdom
cn_bath = 'Bathymetry'

&namzgr
ln_isfcav = .false.
```

##### `1_namelist_cfg`:
```
&namcfg
ln_dept_mid = .true.
cp_cfg      = "WED" 
jp_cfg      = 12   
jpidta      = 188
jpjdta      = 248
jpkdta      = 75   
Ni0glo      = 188
Nj0glo      = 248
jpkglo      = 75
jperio      = 0   
ln_use_jattr = .false.  
ln_domclo = .false.     

&namagrif
ln_remove_closedseas = .false.
```

##### `AGRIF_FixedGrids.in`
```
1
70 130 140 220 3 3 3
0
```

#### e) ISF_AGRIF_r1b3
```
mkdir ${WRK}/isf_agrif_r1b3
cd ${WRK}/isf_agrif_r1b3
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```
We then modify the following variables 

##### `1_namelist_cfg`:
```
&namdom
nn_bathy    =    3
ln_lin_int  = .false.

&namcfg
ln_dept_mid = .true.
cp_cfg      = "WED" 
jp_cfg      = 25   
jpidta      = 68
jpjdta      = 88
jpkdta      = 75   
Ni0glo      = 68
Nj0glo      = 88
jpkglo      = 75
jperio      = 0   
ln_use_jattr = .false.  
ln_domclo = .false.     

&namzgr
ln_isfcav   = .true.

&namzgr_isf
rn_isfdep_min  = 20.     
rn_glhw_min    =  0.01   
rn_isfhw_min   = 10       
ln_isfchannel  = .false.  
ln_isfconnect  = .false. 
nn_kisfmax     = 999   
rn_zisfmax     = 7000.  
ln_isfcheminey = .true. 
ln_isfsubgl    = .true. 
rn_isfsubgllon =  0.0    
rn_isfsubgllat =  0.0     

&namagrif
ln_remove_closedseas = .false.
```

##### `AGRIF_FixedGrids.in`
```
1
70 130 140 220 1 1 1
0
```

#### f) ISF_AGRIF_r3b3
```
mkdir ${WRK}/isf_agrif_r3b3
cd ${WRK}/isf_agrif_r3b3
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```
We then modify the following variables 

##### `1_namelist_cfg`:
```
&namdom
nn_bathy    =    3
ln_lin_int  = .false.

&namcfg
ln_dept_mid = .true.
cp_cfg      = "WED" 
jp_cfg      = 12   
jpidta      = 188
jpjdta      = 248
jpkdta      = 75   
Ni0glo      = 188
Nj0glo      = 248
jpkglo      = 75
jperio      = 0   
ln_use_jattr = .false.  
ln_domclo = .false.  

&namzgr
ln_isfcav   = .true.

&namzgr_isf
rn_isfdep_min  = 20.     
rn_glhw_min    =  0.01   
rn_isfhw_min   = 10       
ln_isfchannel  = .false.  
ln_isfconnect  = .false. 
nn_kisfmax     = 999   
rn_zisfmax     = 7000.  
ln_isfcheminey = .true. 
ln_isfsubgl    = .true. 
rn_isfsubgllon =  0.0    
rn_isfsubgllat =  0.0     

&namagrif
ln_remove_closedseas = .false.
```

##### `AGRIF_FixedGrids.in`
```
1
70 130 140 220 3 3 3
0
```

#### g) ISF_AGRIF_r3b2
```
mkdir ${WRK}/isf_agrif_r3b2
cd ${WRK}/isf_agrif_r3b2
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s ../WED025_agrif_demonstrator_ancils/1_bathy_meter_WED025.r3.nc 1_bathy_meter.nc
ln -s ../WED025_agrif_demonstrator_ancils/1_coordinates_WED025.r3.nc 1_coordinates.nc
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/enmasse/795_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```

We then modify the following variables 

##### `1_namelist_cfg`:

```
&namdom
cn_fisfd = 'bathy_meter.nc'
cn_bath  = 'Bathymetry_isf'
cn_visfd = 'isf_draft'

&namcfg
ln_dept_mid = .true.
cp_cfg      = "WED" 
jp_cfg      = 12   
jpidta      = 188
jpjdta      = 248
jpkdta      = 75   
Ni0glo      = 188
Nj0glo      = 248
jpkglo      = 75
jperio      = 0   
ln_use_jattr = .false.  
ln_domclo = .false.      

&namzgr
ln_isfcav   = .true.

&namzgr_isf
rn_isfdep_min  = 20.     
rn_glhw_min    =  0.01   
rn_isfhw_min   = 10       
ln_isfchannel  = .false.  
ln_isfconnect  = .false. 
nn_kisfmax     = 999   
rn_zisfmax     = 7000.  
ln_isfcheminey = .true. 
ln_isfsubgl    = .true. 
rn_isfsubgllon =  0.0    
rn_isfsubgllat =  0.0     

&namagrif
ln_remove_closedseas = .false.
```

##### `AGRIF_FixedGrids.in`
```
1
70 130 140 220 3 3 3
0
```

### 4) Plots of configurations' model domain

#### `isf`

<img width="300" alt="isf_c_dom" src="https://github.com/user-attachments/assets/3e612f63-97ea-4a3f-9342-1d7c93de465d" />

#### `agrif_r3b2`

<img width="300" alt="agrif_r3b2_c_dom" src="https://github.com/user-attachments/assets/d1bbf181-1244-4a86-9ab3-930fdeca4088" />

#### `isf_agrif_r1b3`

<img width="300" alt="isf_agrif_r1b3_dom" src="https://github.com/user-attachments/assets/f1478aca-fd15-4937-9090-237a88db1bb9" />

#### `isf_agrif_r3b2`

<img width="300" alt="isf_agrif_r3b2_dom" src="https://github.com/user-attachments/assets/5eab0d1d-8e6f-45b8-b793-8818a85b3bb6" />

