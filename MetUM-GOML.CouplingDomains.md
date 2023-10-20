[[Image(cplwght_web.png,350px,right)]]

# MetUM-GOML coupling domains

Several coupling domains, with accompanying MC-KPP executables and coupling-weight files, already exist on ARCHER and are ready for you to use. A coupling domain has to be defined separately at each UM horizontal resolution; not all domains listed below are available at all resolutions, so please read carefully.

Some coupling domains have an associated MC-KPP setup script, which you will need to modify and run according to the [wiki:MetUM-GOML/Documentation MetUM-GOML documentation].  For domains without a script, you will need to modify an existing script to use the correct KPP executable and coupling-weight file.  Note that the setup scripts are appropriate for free simulations, in which pre-computed temperature and salinity corrections are applied.  If you need to compute your own corrections (e.g., because you have made changes to the atmospheric model, or are using a different MetUM-GOML version) then you should use the versions of these scripts that replace the "ocnSclim_ocnTclim" with "ocnS15day_ocnT15day".  Not all scripts have corresponding relaxation versions.  You must still specify the appropriate NamelistOptions for computing temperature and salinity corrections.

Note: All setup scripts are in `/work/n02/n02/pappas/hadgem3-kpp/setup_scripts`

Note: All coupling-weight files are in `/work/n02/n02/pappas/kpp/ancillaries/cplwght`

Note: All executables are in `/work/n02/n02/pappas/hadgem3-kpp/kpp_executables`


| *Name* | *Domain* | *Vn*| *Resolution* | *Setup script* | *Executable* | *Coupling weight* | *Comments* |
| ------ | -------- | ----| ------------ | ------ ------- | ------------ | --------- ------- | ---------- |
| Near-global | To sea-ice edge | 2.0 | N96 (ENDGAME) | setup_hadgem3-kpp_run_vn85_nrglobal_n96e_ocnSclim_ocnTclim.ksh | KPP_ocean.1m.nrglobal.n96e | kpp_cplwght_n96e.5ptblend.nrglobal.nc |
| Near-global | To sea-ice edge | 1.0 | N96 | setup_hadgem3-kpp_run_vn78_nrglobal_n96_ocnSclim_ocnTclim.ksh | KPP_ocean.1m.nrglobal.n96 | kpp_cplwght_n96.5ptblend.nrglobal.nc |
| Near-global | To sea-ice edge | 1.0 | N216 | setup_hadgem3-kpp_run_vn78_nrglobal_n216_ocnSclim_ocnTclim.ksh | KPP_ocean.1m.nrglobal.n216 | kpp_cplwght_n216.12ptblend.nrglobal.nc |
| Near-global | To sea-ice edge | 1.0 | N512 | setup_hadgem3-kpp_run_vn78_nrglobal_n512_test.ksh | KPP_ocean.1m.nrglobal.n512 | kpp_cplwght_n512.30ptblend.nrglobal.nc | Relaxation only |
| 50 degrees | 50S-50N, 0-360E | 1.0 | N96 | setup_hadgem3-kpp_run_vn78_50S50N_ocnSclim_ocnTclim.ksh | KPP_ocean.1m.50S50N | kpp_cplwght_n96.5ptblend.50S-50N_0-360E.nc
| Tropics | 30S-30N, 0-360E | 1.0 | N96 | setup_hadgem3-kpp_run_vn78_30S30N_ocnSclim_ocnTclim.ksh | KPP_ocean.1m.30S30N | kpp_cplwght_n96.5ptblend.extend_to_360E.nc
| Warm Pool | 30S-30N, 20-200E | 1.0 | N96 | None | KPP_ocean.1m.200E | kpp_cplwght_n96.5ptblend.extend_to_200E.nc
| Indian Ocean | 30S-30N, 20-105E | 1.0 | N96 | None | ?? | kpp_cplwght_n96.5ptblend.extend_to_105E.nc
