# List of MetUM-GOML simulations

This page lists [wiki:MetUM-GOML MetUM-GOML] simulations performed so far.  Some simulations have data available that you are welcome to analyse, although please contact [mailto:n.p.klingaman@rading.ac.uk Nick Klingaman] first to avoid duplication of effort.

All simulations use MetUM GA3 atmosphere and MC-KPP version 1.0.

Jump to a category of simulation:
 * [Future Weather N96](#FW96) - Despite the name, these are present-day simulations at N96 (~135km) horizontal resolution.
 * [Future Weather N216](#FW216) - Present-day simulations and N216 (~60km) horizontal resolution.
 * [1.5x entrainment simulations](#highent) - Simulations that Nick has run with increased entrainment and regional coupling.

## Future Weather N96 simulations == <a id="FW96"></a>

_Note_: All simulations use standard entrainment.<br />
_Note_: 1, 2 and 3 refer to ensemble members; simulations are identical except for initial conditions.


| *UM run ID* | *Description* | *Resolution* | *Coupled?* | *Coupling region or SST* | *Length* | *Where?* | *Path* | *Comments* |
| --- --- --- | ------------- | ------------ | ---------- | --------- ------ -- ---- | -------- | -------- | ------ | ---------- |
| xilah | Future Wx relaxation | N96 | Yes | To sea-ice edge | 10 years | Not available | Not available | With 15-day relaxation on ocean T and S |
| xilai | Future Wx coupled 1 | N96 | Yes | To sea-ice edge | 45 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilai | Uses corrections from xilah |
| xilaj | Future Wx coupled 2 | N96 | Yes | To sea-ice edge | 25 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilaj | Uses corrections from xilah |
| xilak | Future Wx coupled 3 | N96 | Yes | To sea-ice edge | 25 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilak | Uses corrections from xilah |
| xilap | Future Wx clim SST 1 | N96 | No | Clim SSTs from xila[i,j,k] | 25 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilap | Clim SST from years 6-25 of each run |
| xilaq | Future Wx clim SST 2 | N96 | No | Clim SSTs from xila[i,j,k] | 25 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilaq | Clim SST from years 6-25 of each run |
| xilar | Future Wx clim SST 3 | N96 | No | Clim SSTs from xila[i,j,k] | 25 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilar | Clim SST from years 6-25 of each run |
| xilas | Future Wx vary SST 1 | N96 | No | 31-day SSTs from xilai | 40 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilas | |
| xilat | Future Wx vary SST 2 | N96 | No | 31-day SSTs from xilaj | 25 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilat | |
| xilau | Future Wx vary SST 3 | N96 | No | 31-day SSTs from xilak | 25 years | ARCHER RDF | /nerc/n02/n02/lhirons/xilau | |

## Future Weather N216 simulations == <a id="FW216"></a>

_Note_: All simulations use standard entrainment.<br />
_Note_: After year l0, simulations are restarted from i0 under a different identifier; see comments.  Replace run identifier in path to find data.<br />
_Note_: 1, 2 and 3 refer to ensemble members; simulations are identical except for initial conditions.


| *UM run ID* | *Description* | *Resolution* | *Coupled?* | *Coupling region or SST* | *Length* | *Where?* | *Path* | *Comments* |
| --- --- --- | ------------- | ------------ | ---------- | --------- ------ -- ---- | -------- | -------- | ------ | ---------- |
| xjhwa | Future Wx relaxation | N216 | Yes | To sea-ice edge | 10 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwa | 15-day relaxation on ocean T and S |
| xjhwb | Future Wx coupled 1 | N216 | Yes | To sea-ice edge | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwb | Continued in xjhwk, uses corrections from xjhwa  |
| xjhwc | Future Wx coupled 2 | N216 | Yes | To sea-ice edge | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwc | Continued in xjhwl, uses corrections from xjhwa  |
| xjhwd | Future Wx coupled 3 | N216 | Yes | To sea-ice edge | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwd | Continued in xjhwm, uses corrections from xjhwa  |
| xjhwe | Future Wx vary SST 1 | N216 | No | 31-day SSTs from xjhwb | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwe | Continued in xjhwn |
| xjhwf | Future Wx vary SST 2 | N216 | No | 31-day SSTs from xjhwc | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwf | Continued in xjhwo |
| xjhwg | Future Wx vary SST 3 | N216 | No | 31-day SSTs from xjhwd | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwg | Continued in xjhwp |
| xjhwh | Future Wx clim SST 1 | N216 | No | Clim SSTs from xjhw[b,c,d] | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwh | Continued in xjhwq, clim SSTs from years 3-22 of each run |
| xjhwi | Future Wx clim SST 2 | N216 | No | Clim SSTs from xjhw[b,c,d] | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwi | Continued in xjhwr, clim SSTs from years 3-22 of each run |
| xjhwj | Future Wx clim SST 3 | N216 | No | Clim SSTs from xjhw[b,c,d] | 22 years | JASMIN | /group_workspaces/jasmin/futureweather/xjhwj | Continued in xjhws, clim SSTs from years 3-22 of each run |

## 1.5x entrainment experiments == <a id="highent"></a>


| *UM run ID* | *Description* | *Resolution* | *Coupled?* | *Coupling region or SST* | *Length* | *Where?* | *Path* | *Comments* |
| --- --- --- | ------------- | ------------ | ---------- | --------- ------ -- ---- | -------- | -------- | ------ | ---------- |
| xihvl | Tropics-only relaxation | N96 | Yes | 30N-30S only | 10 years | Archer RDF | /work/n02/n02/pappas/xihvl | 1.5x entrainment, 15-day relaxation on ocean T and S |
| xihvm | Tropics-only | N96 | Yes | 30N-30S only | 25 years | Reading | /home/ss901165/um_output6/xihvm | 1.5x entrainment, uses corrections from xihvl  |
| xihvc | 50N-50S relaxation | N96 | Yes | 50N-50S only | 10 years | Archer RDF | /work/n02/n02/pappas/xihvc | 1.5x entrainment, 15-day relaxation on ocean T and S |
| xihvd | Coupled 50N-50S | N96 | Yes | 50N-50S only | 60 years | Reading | /home/ss901165/um_output6/xihvd | 1.5x entrainment, uses corrections from xihvc |
| xihvx | 31-day SST 50N-50S | N96 | No | 31-day SST from xihvd | 29 years | Reading | /home/ss901165/um_output6/xihvx | 1.5x entrainment, SSTs from years 1-29 of xihvd |
| xihvy | 15-day SST 50N-50S | N96 | No | 15-day SST from xihvd | 29 years | Reading | /home/ss901165/um_output6/xihvy | 1.5x entrainment, SSTs from years 1-29 of xihvd |
