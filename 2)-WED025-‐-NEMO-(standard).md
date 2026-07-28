Here we test the standard NEMO-AGRIF code in three configurations of the WED025 testcase: 

1) The standard 1/4 deg configuration with open ISF and no AGRIF zooms;
2) A 1/4 deg configuration with closed ISF and one 1/12 deg AGRIF zoom with 1/4 deg bathymetry (inherited from the parent);
3) A 1/4 deg configuration with closed ISF and one 1/12 deg AGRIF zoom with 1/12 deg bathymetry;

## COMPILATION
a) Clone `branch_5.0`:
``` 
cd /data/users/diego.bruciaferri/NEMO/branch_5.0/
git clone https://forge.nemo-ocean.eu/nemo/nemo.git wed025_cntrl
cd wed025_cntrl
git checkout 8e1eea725f668b0900ceb0d7f1554e28de1d1c1b # this is the commit from where my dev branch branched off 
```

b) Add the [arch-EX_METO_5.0.1.fcm](https://github.com/oceandie/ENMASSE_3.3/blob/main/arch-EX_METO_5.0.1.fcm) arch file for the new supercomputer to `wed025_cntrl/arch/UKMO`.

c) Compile NEMO (after copying everything on exa)

First, add `NST` to the list of src code for the WED025 test-case in the `cfgs/ref_cfgs.txt` file:
```
...
WED025 OCE ICE NST
```

Then
```
source ~/NEMO/load_hpc_modules_xios3.sh # note, I use XIOS3@rev2734
./makenemo -m EX_METO -r WED025 -n WED025_isf -j 8 --add_key 'key_xios3 key_nosignedzero'
./makenemo -m EX_METO -r WED025 -n WED025_agrif -j 8 --del_key 'key_isf' --add_key 'key_xios3 key_nosignedzero key_agrif'
```

## EXPERIMENTS

First, we create the working dir:

```
mkdir -p $DATADIR/WED025_exp/cntrl/{isf,agrif_3,agrif_2}
```

### ISF 
```
cd $DATADIR/WED025_exp/cntrl/isf

ln -s $DATADIR/DOMAINcfg_exp/WED025_v5/WED025_demonstrator_forcings/chlorophyll_WED025.nc .
ln -s $DATADIR/DOMAINcfg_exp/WED025_v5/WED025_demonstrator_forcings/coordinates_bdy_WED025.nc .
ln -s $DATADIR/DOMAINcfg_exp/WED025_v5/WED025_demonstrator_forcings/isfmlt_par.nc .
ln -s $DATADIR/DOMAINcfg_exp/WED025_v5/WED025_demonstrator_forcings/namelist_cfg .
ln -s $DATADIR/DOMAINcfg_exp/WED025_v5/WED025_demonstrator_forcings/*JRA* .
ln -s $DATADIR/DOMAINcfg_exp/WED025_v5/WED025_demonstrator_forcings/WED025_* .
ln -s $DATADIR/DOMAINcfg_exp/WED025_v5/isf/domain_cfg.nc .
ln -s ~/NEMO/branch_5.0/wed025_cntrl/cfgs/WED025_isf/EXP00/*.xml .
ln -s ~/NEMO/branch_5.0/wed025_cntrl/cfgs/WED025_isf/EXP00/nemo .
ln -s ~/NEMO/branch_5.0/wed025_cntrl/cfgs/WED025_isf/EXP00/namelist_ice_* .
ln -s ~/NEMO/branch_5.0/wed025_cntrl/cfgs/WED025_isf/EXP00/namelist_ref .
```

b) Using the [iodef.xml](https://github.com/oceandie/ENMASSE_3.3/blob/main/iodef.xml) for using xios3 in detached mode (removing the old one).

c) Running nemo copying in the working directory [run_nemo.sh](https://github.com/oceandie/ENMASSE_3.3/blob/main/run_nemo.sh) and using
```
qsub run_nemo.sh
```