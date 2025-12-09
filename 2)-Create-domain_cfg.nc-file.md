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