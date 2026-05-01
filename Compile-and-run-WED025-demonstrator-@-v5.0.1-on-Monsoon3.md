## 1) COMPILING NEMO and DOMAINcfg tool
a) Clone NEMO-5.0.1 branch:
``` 
cd /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/
git clone --branch 5.0.1 https://forge.nemo-ocean.eu/nemo/nemo.git WED025_xios3
cd WED025_xios3
```

b) Add the [arch-EX_METO_5.0.1.fcm](https://github.com/oceandie/ENMASSE_3.3/blob/main/arch-EX_METO_5.0.1.fcm) arch file for the new supercomputer to `/data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/arch/UKMO`.

c) Compile NEMO
```
source /data/users/diego.bruciaferri.mon/NEMO/ukmo_utils/load_hpc_modules_xios3.sh
./makenemo -m EX_METO -r WED025 -n WED025_dem_rk3 -j 8 --add_key 'key_xios3 key_nosignedzero' 
```

d) Compile DOMAINcfg tool

```
cd tools 
./maketools -n DOMAINcfg -m EX_METO
```

## 2) CREATE domain_cfg.nc FILE

a) Creating working dir:
```
mkdir -p /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v5.0.1/isf
cd /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v5.0.1/isf
```

b) Linking needed files:
```
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/tools/DOMAINcfg/make_domain_cfg.exe .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/tools/DOMAINcfg/namelist_ref .
```
c) Modify the `namelist_cfg` as detailed in https://github.com/bguelk/WED025_Demonstrator/blob/main/Tutorial1.md .

d) Run the tool using [run_domcfg.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_domcfg.sh).

## 3) CREATE ANCILLARY FILES FOR AGRIF ZOOM

### a) Remapping weights for JRA

```
cd /data/users/diego.bruciaferri.mon/WED025/rmp_wgt/jra/
python create_weights.py
'''

### b) Runoff from rivers and icebergs

```
cd /data/users/diego.bruciaferri.mon/WED025/rmp_wgt/ancil/
python create_agrif_runoff_file.py
python create_agrif_icb_file.py
``` 
## 4) RUN WED025 DEMONSTRATOR

a) Create working directory and link all the needed files

```
mkdir -p /data/users/diego.bruciaferri.mon/WED025/NEMO5.0.1/WED025_run
cd /data/users/diego.bruciaferri.mon/WED025/NEMO5.0.1/WED025_run
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/isfmlt_par.nc .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/namelist_cfg .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/*JRA* .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/WED025_* .
ln -s /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v5.0.1/isf/domain_cfg_WED025_v5.0.1.nc domain_cfg.nc 
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/cfgs/WED025_dem_rk3 /EXP00/*.xml .
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/cfgs/WED025_dem_rk3/EXP00/nemo .
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/cfgs/WED025_dem_rk3/EXP00/namelist_ice_* .
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/cfgs/WED025_dem_rk3/EXP00/namelist_ref .
```

b) Using the [iodef.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef.xml) for using xios3 in detached mode (removing the old one).

c) Running nemo copying in the working directory [run_nemo.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_nemo.sh) and using
```
qsub run_nemo.sh
```