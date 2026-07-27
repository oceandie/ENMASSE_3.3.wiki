## 1) COMPILING NEMO and DOMAINcfg tool
a) Clone NEMO-4.2.2 branch:

```
cd /data/users/diego.bruciaferri.mon/NEMO/v4.2.2/
git clone --branch 4.2.2 https://forge.nemo-ocean.eu/nemo/nemo.git 4.2.2_for_WED025_xios3
cd 4.2.2_for_WED025_xios3
```

b) Add the [arch-EX_METO_4.2.2.fcm](https://github.com/oceandie/ENMASSE_3.3/blob/main/arch-EX_METO_4.2.2.fcm) arch file for the new supercomputer to `/data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/arch/UKMO`.

c) Include the following modifications for using `xios3`:

> *) [Some fixes to avoid `zoom_domain` and `zoom_axis` deprecation warnings with XIOS 3](https://forge.nemo-ocean.eu/devs/ukmo/gosi/gosi/-/commit/ca65a6c0bff14bf9439780e0afaffdb04d46c753)

> *) [Redirect XIOS stdout/stderr to separate files to avoid warning spam in job.err](https://forge.nemo-ocean.eu/devs/ukmo/gosi/gosi/-/commit/b65edaa0c61b8bd749c863fca6f3f6d31087a05e)

> *) NOT necessary if you use the `add_key` tool!! Add `key_xios3` to `/data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/cfgs/WED025/cpp_WED025.fcm`:

```
 bld::tool::fppkeys key_xios key_xios3 key_si3 key_qco key_isf
```

d) Compile NEMO

```
source /data/users/diego.bruciaferri.mon/NEMO/ukmo_utils/load_hpc_modules_xios3.sh
./makenemo -m EX_METO -r WED025 -n WED025_xios3_isf -j 8 add_key 'key_xios3'
#./makenemo -m EX_METO -r WED025 -n 'WED025_demonstrator' -j 8
```

e) Compile DOMAINcfg tool

```
cd tools 
./maketools -n DOMAINcfg -m EX_METO
```

## 2) CREATE domain_cfg.nc FILE

a) Creating working dir:
```
mkdir /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v4.2.2
cd /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v4.2.2
```

b) Linking needed files:
```
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
ln -s /data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/tools/DOMAINcfg/make_domain_cfg.exe .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/namelist_cfg_dom namelist_cfg
ln -s /data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/tools/DOMAINcfg/namelist_ref .
```

c) Modify the `namelist_cfg` as detailed in Sec.4.4 of `"WED025_Demonstrator_Instructions.pdf"`.

d) Run the tool using [run_domcfg.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_domcfg.sh).

## 3) RUN WED025 DEMONSTRATOR

a) Create working directory and link all the needed files
```
mkdir /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_run
cd /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_run
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/isfmlt_par.nc .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/namelist_cfg .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/*JRA* .
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/WED025_* .
ln -s /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v4.2.2/domain_cfg_WED025_v4.2.2.nc domain_cfg.nc 
ln -s /data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/cfgs/WED025_demonstrator/EXP00/*.xml .
ln -s /data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/cfgs/WED025_demonstrator/EXP00/nemo .
ln -s /data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/cfgs/WED025_demonstrator/EXP00/namelist_ice_* .
ln -s /data/users/diego.bruciaferri.mon/NEMO/v4.2.2/4.2.2_for_WED025_xios3/cfgs/WED025_demonstrator/EXP00/namelist_ref .
```

b) Using the [iodef.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef.xml) for using xios3 in detached mode (removing the old one).

c) Running nemo copying in the working directory [run_nemo.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_nemo.sh] and using
```
qsub run_nemo.sh
```