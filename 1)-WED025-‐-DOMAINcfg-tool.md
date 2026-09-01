## COMPILATION
### 1) Clone the development branch
``` 
cd /data/users/diego.bruciaferri/NEMO/main/
git clone https://forge.nemo-ocean.eu/nemo/nemo.git 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part
cd 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part
git switch 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part
```

### 2) Copying to the HPC

We transfer everything on the HPC since it is where we are going to test our developments.

```
rsync -avzP 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part/ exab:/home/users/diego.bruciaferri/NEMO/main/795_domcfg_no_agrif
rsync -avzP 795-enable-open-under-ice-shelves-cavities-in-agrif-zooms-domaincfg-part/ exab:/home/users/diego.bruciaferri/NEMO/main/795_domcfg_agrif
```

### 3) Compile DOMAINcfg tool

`source ~/NEMO/load_hpc_modules_xios3.sh # N.B: I use XIOS3@rev2734`

#### a) NO AGRIF case (CNTRL):
```
cd ~/NEMO/main/795_domcfg_no_agrif/tools
./maketools -n DOMAINcfg -m EX_METO
```

#### b) AGRIF case: 
First, add `key_agrif` to `~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/cpp_DOMAINcfg.fcm`.
Then,

```
cd ~/NEMO/main/795_domcfg_agrif/tools
./maketools -n DOMAINcfg -m EX_METO
```

## DOMCFG TESTS

### 1) Working dir:
a) `mkdir -p $DATADIR/DOMAINcfg_exp/WED025_v5; cd $DATADIR/DOMAINcfg_exp/WED025_v5`

b) Download the `WED025_demonstrator_forcings.tar.zip` data from https://zenodo.org/records/6817000 into `$DATADIR/DOMAINcfg_exp/WED025_v5/`. Then
```
unzip -p WED025_demonstrator_forcings.tar.zip | tar -xf -
```

b) Download the `WED025_agrif_demonstrator_ancils.tar.zip` data from ADD ZENODO ARCHIVE into `$DATADIR/DOMAINcfg_exp/WED025_v5/`. Then
```
unzip -p WED025_agrif_demonstrator_ancils.tar.zip | tar -xf -
```

d) Modify `$DATADIR/DOMAINcfg_exp/WED025_v5/WED025_demonstrator_forcings/namelist_cfg_dom` to adapt

 *) Dimensions and name of the configuration:
```
!-----------------------------------------------------------------------  
&namcfg ! parameters of the configuration  
!-----------------------------------------------------------------------  
cp_cfg = "WED" ! name of the configuration  
jpidta = 322 ! 1st lateral dimension ( >= jpi )  
jpjdta = 328 ! 2nd " " ( >= jpj )  
jpkdta = 75 ! number of levels ( >= jpk )  
Ni0glo = 322 ! 1st dimension of global domain --> i =jpidta  
Nj0glo = 328 ! 2nd - - --> j =jpjdta  
jpkglo = 75  

Check whether you need to adapt ln_dept_mid = .true.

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

| EXP NAME       | ISF | AGRIF | NEMO branch | Child's refinement factor | Child bathy/isf_draft | Aim of the test                                     | Tested |
| -------------- | --- | ----- | ----------- | ------------------------- | --------------------- | --------------------------------------------------- | ------ |
| `ISF_c`          |  Y  |  N    |     main    |           n.a.            |         n.a.          | ISF control                                         |   [x]  |
| `ISF_d`          |  Y  |  N    |     795     |           n.a.            |         n.a.          | against `ISF_c` (not breaking previous functionality) |   [x]  |
| `AGRIF_r3b2_c`   |  N  |  Y    |     main    |            3              |     `nn_bathy = 2`    | AGRIF control                                       |   [x]  |
| `AGRIF_r3b2_d`   |  N  |  Y    |     795     |            3              |     `nn_bathy = 2`    | against `AGRIF_r3b2_c` (not breaking previous functionality) |   [x]  |
| `ISF_AGRIF_r1b3` |  Y  |  Y    |     795     |            1              |     `nn_bathy = 3`    | against `ISF_c` (testing new functionality)           |   [x]  |
| `ISF_AGRIF_r3b2` |  Y  |  Y    |     795     |            3              |     `nn_bathy = 2`    | against `ISF_c` (testing new functionality)           |   [x]  |

To launch the exp, I use [run_domcfg.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_domcfg.sh).

#### a) ISF
```
mkdir isf
cd isf
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
ln -s ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s ~/NEMO/main/795_domcfg_no_agrif/tools/DOMAINcfg/namelist_ref .
ln -s ~/NEMO/main/795_domcfg_no_agrif/tools/DOMAINcfg/make_domain_cfg.exe .

qsub run_domcfg.sh
```

#### b) AGRIF_3
```
mkdir agrif_3
cd agrif_3
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s  ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```
We then modify the following variables 

##### `namelist_cfg`:
```
&namdom
cn_bath = 'Bathymetry'

&namcfg
ln_dept_mid = .true.

&namzgr
ln_isfcav = .false.
```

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

&namagrif
ln_remove_closedseas = .false.

```

##### `AGRIF_FixedGrids.in`
```
1
70 130 140 220 3 3 3
0
```

#### c) ISF_AGRIF_3
```
mkdir isf_agrif_3
cd isf_agrif_3
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s  ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```
We then modify the following variables 

##### `namelist_cfg`:
```
&namcfg
ln_dept_mid = .true.
```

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

&namagrif
ln_remove_closedseas = .false.
```

##### `AGRIF_FixedGrids.in`
```
1
70 130 140 220 3 3 3
0
```

#### d) AGRIF_2
```
mkdir agrif_2
cd agrif_2
ln -s ../WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s ../WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
cp    ../WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s  ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/namelist_ref .
ln -s  ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp     namelist_ref 1_namelist_ref
cp     ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg
cp     ~/NEMO/main/795_domcfg_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
```
TBC