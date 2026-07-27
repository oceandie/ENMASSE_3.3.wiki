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
cp    /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/tools/DOMAINcfg/namelist_cfg .
ln -s /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/tools/DOMAINcfg/namelist_ref .
cp    /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/tools/DOMAINcfg/namelist_cfg 1_namelist_cfg-tmask_as_WED025
cp    /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3_agrif/tools/DOMAINcfg/AGRIF_FixedGrids.in .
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

d) Modify `AGRIF_FixedGrids.in` as follows:

```
1
70 130 140 220 1 1 1
0
```

e) Run `python make_namelist.py` to get the dimensions of the zoom.

f) Modify `1_namelist_cfg-tmask_as_WED025` as follows:

```
     nn_bathy    =    3
...
     cn_fcoord   =  ''                               
     cn_topo     =  ''                                
     cn_bath     =  ''                              
     cn_lon      =  ''                               
     cn_lat      =  '' 
...
     ln_dept_mid = .true.                                                                                                                                                      
     cp_cfg      =     "WED"                              
     jp_cfg      =     025                            
     jpidta      =      68                                                                              
     jpjdta      =      88                                                                              
     jpkdta      =      75                                           
     Ni0glo      =      68                                                                               
     Nj0glo      =      88                                                                               
     jpkglo      =      75                                                                                                                                                            
     jperio      =       0            
     ln_use_jattr = .false.     
     ln_domclo = .false. 
...
&namagrif             
     ln_remove_closedseas = .false.                          
\
```

g) Then

```
rm 1_namelist_cfg 
ln -s 1_namelist_cfg-tmask_as_WED025 1_namelist_cfg
```

h) Run the tool using [run_domcfg.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_domcfg.sh).

## 3) CREATE ANCILLARY FILES FOR AGRIF ZOOM

### a) Remapping weights for JRA

```
cd /data/users/diego.bruciaferri.mon/WED025/rmp_wgt/jra/
python create_weights.py
```

### b) Runoff from rivers and icebergs

```
cd /data/users/diego.bruciaferri.mon/WED025/rmp_wgt/ancil/
python create_agrif_runoff_file.py
python create_agrif_icb_file.py
``` 