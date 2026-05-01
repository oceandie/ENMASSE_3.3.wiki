## 1) COMPILING NEMO and DOMAINcfg tool
a) Clone NEMO-5.0.1 branch:
``` 
cd /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/
git clone --branch 5.0.1 https://forge.nemo-ocean.eu/nemo/nemo.git WED025_xios3_agrif
cd WED025_xios3_agrif
```

b) Add the [arch-EX_METO_5.0.1.fcm](https://github.com/oceandie/ENMASSE_3.3/blob/main/arch-EX_METO_5.0.1.fcm) arch file for the new supercomputer to `/data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/arch/UKMO`.

c) NEMO compilation

First, add `NST` to the list of src code for the WED025 test-case in the `cfgs/ref_cfgs.txt` file: 
```
...
WED025 OCE ICE NST
```

Then, compile NEMO as

```
source /data/users/diego.bruciaferri.mon/NEMO/ukmo_utils/load_hpc_modules_xios3.sh
./makenemo -m EX_METO -r WED025 -n WED025_agrif_mlf -j 8 --del_key 'key_RK3 key_isf' --add_key 'key_xios3 key_nosignedzero key_agrif'
```

d) Compile DOMAINcfg tool

First add `key_agrif` to `tools/DOMAINcfg/cpp_DOMAINcfg.fcm`. Then

```
cd tools 
./maketools -n DOMAINcfg -m EX_METO
```

## 2) CREATE domain_cfg.nc FILE

a) Creating working dir:
```
mkdir -p /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v5.0.1/agrif
cd /data/users/diego.bruciaferri.mon/DOMAINcfg_exp/WED025_v5.0.1/agrif
```

b) Linking needed files:
```
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/bathy_meter_WED025.nc bathy_meter.nc
ln -s /data/users/diego.bruciaferri.mon/WED025/NEMO4.2.2/WED025_demonstrator_forcings/coordinates_WED025.nc coordinates.nc
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/tools/DOMAINcfg/make_domain_cfg.exe .
cp    /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/tools/DOMAINcfg/namelist_cfg namelist_cfg
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/tools/DOMAINcfg/namelist_ref .
```
c) Modify the `namelist_cfg` as follows:

```
     cn_bath     =  'Bathymetry_isf'
... 
     rn_hmin     = 10.0                                                                                                                                                          
     rn_rdt      =  5760.                                                                                                                                                            
...
     ln_dept_mid = .true.                           
     !                                                                                          
     cp_cfg      =  "WED"                                   
     jp_cfg      =     025                             
     jpidta      =     322                                  
     jpjdta      =     328                            
     jpkdta      =      75                       
     Ni0glo      =     322                           
     Nj0glo      =     328                  
     jpkglo      =      75                                                                                                                                                          
     jperio      =       0                                
     ln_domclo = .false.
...
     rn_shlat    =  0 
     ln_vorlat   = .false.                                      
```

d) Run the tool using [run_domcfg.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_domcfg.sh).