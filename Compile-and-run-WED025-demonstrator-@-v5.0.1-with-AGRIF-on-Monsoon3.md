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