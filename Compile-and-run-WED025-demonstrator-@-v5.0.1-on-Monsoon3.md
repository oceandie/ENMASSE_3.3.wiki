## 1) COMPILING NEMO and DOMAINcfg tool
a) Clone NEMO-5.0.1 branch:
``` 
cd /data/users/diego.bruciaferri.mon/NEMO/v5.0.1/
git clone --branch 5.0.1 https://forge.nemo-ocean.eu/nemo/nemo.git WED025_xios3
cd WED025_xios3
```

b) Add the [arch-EX_METO.fcm](https://github.com/oceandie/ENMASSE_3.3/blob/main/arch-EX_METO.fcm) arch file for the new supercomputer to `/data/users/diego.bruciaferri.mon/NEMO/v5.0.1/WED025_xios3/arch/UKMO`.

c) Compile NEMO
```
source /data/users/diego.bruciaferri.mon/NEMO/ukmo_utils/load_hpc_modules_xios3.sh
./makenemo -m EX_METO -r WED025 -n WED025_dem -j 8 --add_key key_xios3
```