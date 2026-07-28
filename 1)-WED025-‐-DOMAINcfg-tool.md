## COMPILING the DOMAINcfg tool
### 1) Clone the development branch:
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

## CREATING domain_cfg.nc FILES

### 1) Working dir:
a) `mkdir -p $DATADIR/DOMAINcfg_exp/WED025_v5/{isf_noagrif,noisf_agrif,isf_agrif}`

b) Download the `WED025_demonstrator_forcings.tar.zip` data from https://zenodo.org/records/6817000 into `$DATADIR/DOMAINcfg_exp/WED025_v5/`. Then
```
unzip -p WED025_demonstrator_forcings.tar.zip | tar -xf -
```

c) Modify `namelist_cfg_dom` to adapt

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
```
 *) Minimum thickness of the ice shelf draft and water column thickness

```
!-----------------------------------------------------------------------  
&namzgr_isf ! isf cavity geometry definition (default: OFF)  
!-----------------------------------------------------------------------  
rn_isfdep_min = 20. ! minimum isf draft tickness (if lower, isf draft set to this value)  
rn_glhw_min = 0.01 ! minimum water column thickness to define the grounding line  
```

### 2) Experiments

| EXP NAME     | ISF | AGRIF | Child bathy/isf_draft | Tested |
| -------------| --- | ----- | --------------------- | ------ |
| ISF (CNTRL)  |  Y  |  N    | n.a.                  |  [x]   |
| AGRIF_3      |  N  |  Y    | `ntopo = 3`           |  [x]   |
| AGRIF_2      |  N  |  Y    | `ntopo = 2`           |  [ ]   |
| ISF_AGRIF_3  |  Y  |  Y    | `ntopo = 3`           |  [x]   |
| ISF_AGRIF_2  |  Y  |  Y    | `ntopo = 2`           |  [ ]   |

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


