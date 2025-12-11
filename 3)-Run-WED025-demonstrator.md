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


