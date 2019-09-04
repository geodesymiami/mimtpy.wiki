1. create commands or notebook so that I can reproduce the Iraq modeling results and plots: data on Xenodo, `save_for_modelling.py $MIMTPY_SAMPLES/Darbandikan.txt`,  modeling commands, commands for final plots.  Your ibis control file input files should be in your ~/insarlab/infiles/lvxr con gihub (see my example):
```
/nethome/famelung/insarlab/infiles[1005] ls
bkv3  famelung	lvxr  sxh733  sxm1611  yzhang1
//login3/nethome/famelung/insarlab/infiles[1006] ll famelung/
total 20
drwxrwxr-x 2 famelung insarlab   512 Feb 14  2019 COMSOL
drwxrwxr-x 2 famelung insarlab   512 Feb 14  2019 COULOMB
drwxrwxr-x 2 famelung insarlab   512 Aug 25 13:44 GBIS_INFILES
drwxrwxr-x 3 famelung insarlab  4096 Sep  3 17:55 GEODMOD_INFILES
drwxrwxr-x 2 famelung insarlab   512 Sep  3 15:26 MIMTFILES
-rw-rw-r-- 1 famelung insarlab    18 Feb 14  2019 README.md
drwxr-xr-x 3 famelung insarlab 16384 Aug 28 22:56 TEMPLATES
```
https://github.com/geodesymiami/rsmas_insar/blob/master/docs/set_up_miami.md

2. refactor save_gbis.py, save_geodmod.py, horzvert.py for a PR to MintPy (so that you reach the next python programming level,  careful naming, Codacy, etc). At least for one of the scripts).

3. take a preliminary decision whether you want to add model options to Mimtpy.

4. create proper plots or notebooks for InSAR data of big quakes (Tangshan, Kashgar, Haiyuan, Bolnay) (including faults, surface rupture, focal mechanism, seismicity). Data versus model plots.  All non-insar data fetched from a server. It should bee such that I can reproduce in Miami.

5. Write Iraq paper.


