# Details of MC-KPP ancillary files

Ancillary files provide initial and boundary conditions for MC-KPP simulations.  All ancillary files must be in netCDF format.  Depending on the type of simulation you are running, one or several ancillary files will be required, while others will be optional.  It is possible, but not recommended, to run without any ancillary files, which will result in MC-KPP using default values for many fields.  Coupled simulations should never be run without at least a land/sea mask ancillary file, with the possible exception of short aquaplanet simulations that do not require temperature and salinity corrections.

This page lists the ancillary files that can be used, indicates when they are required and gives the netCDF dimension and variable names that you must use.

_Important note:_ For all files containing time-varying information, the values of the time (t) variable *must correspond* to the time in the MC-KPP model.  MC-KPP uses its internal time, initialised by the `startt` NamelistOptions and incremented by the length of the timestep (set by `dtsec` and `ndtocn`), to determine which data to read from the ancillary files.  The model compares its internal time against the values of the time (t) variable in the file.  The convention you choose for your time variable is up to you, but we recommend that you consider t=0 to be 1 January of the first year of your simulation.  Whatever convention you choose must be reflected in all time-varying netCDF ancillary files and in your choice of `startt`.  All time values should be specified as the middle of the validity period (e.g., 0.5 for the first value in a file of daily means).

Use these links to quickly jump to a particular ancillary file:
 * [Initial Conditions](#InitCon)
 * [Coupling Weights](#CplWght)
 * [Land fraction and bathymetry](#LandSea)
 * [Reference SSTs](#RefSST)
 * [Sea ice](#SeaIce)
 * [Bottom-point temperatures](#BottomT)
 * [Mixed-layer temperature corrections](#Fcorr)
 * [Depth-varying temperature corrections](#FcorrZ)
 * [Depth-varying salinity corrections](#ScorrZ)
 * [Depth-varying ocean temperature](#OcnT)
 * [Depth-varying ocean salinity](#OcnS)
 * [Optical properties of sea water](#Jerlov)
 * [Surface forcing data](#Fluxes)
 * [Non-solar heat flux relaxation coefficient](#Nonsolar)

## Initial conditions == <a id="InitCon"></a>

*Required:* If the run is not a restart run (`L_RESTART = .FALSE.`).  Used if `L_INITDATA=.TRUE.` <br />
*Location:* Controlled by `initdata_file` <br />
*Horizontal domain:* Equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive north |
| `zvel` | Depth coordinate for velocity | Yes | Yes | User-specified | `zvel` | m | Negative below surface |
| `zsal` | Depth coordinate for salinity | Yes | Yes | User-specified | `zsal` | m |Negative below surface |
| `ztemp` | Depth coordinate for temperature | Yes | Yes | User-specified | `ztemp` | m | Negative below surface |
| `u` | Zonal velocity | No | Yes | N/A | `longitude`,`latitude`,`zvel` | m s^-1^ | Positive westerly |
| `v` | Meridional velocity | No | Yes | N/A | `longitude`,`latitude`,`zvel` | m s^-1^ | Positive westerly |
| `temp` | Temperature | No | Yes | N/A |  `longitude`,`latitude`,`ztemp` | ^o^C | Always positive |
| `sal` | Salinity | No | Yes | N/A |  `longitude`,`latitude`,`zsal` | o/oo | Always positive |<br />
*Notes:* If the depth coordinates `zvel`, `ztemp` and `zsal` do not match the MC-KPP vertical grid, you must specify `L_INTERPINIT`.  MC-KPP will then interpolate the initial conditions to the vertical grid.  Note that no horizontal interpolation is available, so `longitude` and `latitude` must match the MC-KPP horizontal grid.

## Coupling weights == <a id="CplWght"></a>

*Required:* Not used for forced simulations.  Optional for coupled simulations. Used if `L_CPLWGHT=.TRUE.` <br />
*Location:* Controlled by `cplwght_file` <br />
*Horizontal domain:* Equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive north |
| `alpha` | Weight for MC-KPP SSTs | No | Yes | N/A | `longitude`,`latitude` | None | Range: 0 to 1 |
*Notes:* The coupling weight is used to combine MC-KPP and reference SSTs, when MC-KPP is coupled to an atmospheric model.  `alpha` must be between 0 and 1; it is the weight given to the MC-KPP SSTs. (1-alpha) is then the weight given to the reference SSTs.  `alpha` affects only the SST returned to the atmospheric model, not the MC-KPP SST, so it cannot be used to constrain the MC-KPP SST.  If the coupling weight is not specified in a coupled simulation, a weight of 1.0 is assumed everywhere.

## Land fraction and bathymetry == <a id="LandSea"></a>

*Required:* Optional for forced and coupled simulations.  Used if `L_LANDSEA = .TRUE.` or if `L_REGGRID=.FALSE.` <br />
*Location:* Controlled by `landsea_file` <br />
*Horizontal domain:* If coupled to the GFS, must be global; otherwise, must be equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive north |
| `lsm` | Land fraction | No | Yes | N/A | `longitude`,`latitude` | None | Range: 0 to 1 |
| `max_depth` | Bathymetry | No | Yes | N/A | `longitude`,`latitude` | None | Negative below surface |
*Notes:* MC-KPP will run everywhere that the land fraction < 1.0.  The bathymetry is used to constrain the maximum model-diagnosed mixed-layer: the mixed-layer depth will never be deeper than the bathymetry.  Output files will contain diagnostics (e.g., T and S) below the bathymetry, but these are never used in the model.

## Reference sea-surface temperatures == <a id="RefSST"></a>

*Required:* Required for coupled simulations unless coupling globally; for forced simulations, required only if using interactive mixed-layer (single-level) temperature corrections.  Used if `L_CLIMSST = .TRUE.` or `L_FCORR = .TRUE.` <br />
*Location:* Controlled by `sstin_file` <br />
*Horizontal domain:* Global for coupled simulations; for forced simulations, equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | `NX_GLOBE` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | `NY_GLOBE` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `sst` | Reference SSTs | No | Yes | N/A | `longitude`,`latitude`,`t` | K or ^o^C | Obvious |
*Notes:* In coupled simulations, the reference SSTs are combined with the MC-KPP SSTs, using the coupling weights, to produce an SST to return to the atmospheric model.  When computing and applying mixed-layer (single-level) temperature corrections (`L_FCORR`), the reference SSTs provide the SST to which the MC-KPP SST is relaxed.

## Sea ice data == <a id="Seaice"></a>
*Required:* Concentrations are required for coupled simulations (if you want any sea ice in your simulation); other fields are optional for coupled simulations; not required for forced simulations.  Concentrations are used if `L_CLIMICE = .TRUE.`; ice depths are used if `L_CLIM_ICE_DEPTH=.TRUE.`; snow depths are used if `L_CLIM_SNOW_ON_ICE = .TRUE.`  <br />
*Location:* Controlled by `icein_file` <br />
*Horizontal domain:* Global <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | `NX_GLOBE` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | `NY_GLOBE` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `iceconc` | Sea-ice concentration | No | Yes | N/A | `longitude`,`latitude`,`t` | Fraction | Range: 0 to 1 |
| `icedepth` | Sea-ice depth | No | Yes | N/A | `longitude`,`latitude`,`t` | m | Always positive |
| `snowdepth` | Depth of snow on ice | No | Yes | N/A | `longitude`,`latitude`,`t` | m | Always positive |
*Notes:* Sea-ice fields are not modified by MC-KPP; they are passed directly to the atmospheric model.  If not specified, `icedepth` is assumed to be 2.0 metres everywhere and `snowdepth` is assumed to be 0.0 metres everywhere.

## Bottom-point temperatures == <a id="BottomT"></a>
*Required:* Optional for coupled and forced simulations; recommended for coupled simulations.  Used if `L_BOTTOM_TEMP = .TRUE.` <br />
*Location:* Controlled by `bottomin_file` <br />
*Horizontal domain:* Equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `T` | Bottom-point temperatures | No | Yes | N/A | `longitude`,`latitude`,`t` | K or ^o^C | Obvious |
*Notes:* Used to constrain the MC-KPP bottom-point temperatures by overwriting the temperature at the lowest model gridpoint at every timestep.

## Mixed-layer temperature corrections == <a id="Fcorr"></a>
*Required:* Optional for coupled and forced simulations.  Used if `L_FCORR = .TRUE.` <br />
*Location:* Controlled by `fcorrin_file` <br />
*Horizontal domain:* Equal to the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `fcorr` | Temperature corrections | No | Yes | N/A | `longitude`,`latitude`,`t` | W m^-2^ | Positive warms the ocean |
*Notes:* Mixed-layer temperature corrections are three-dimensional fields that provide a single heat-flux correction at each gridpoint and time.  The intention is to correct the entire mixed-layer depth by the SST bias.  At runtime, the value `fcorr` is divided by the product of the density, specific heat and the mixed-layer depth, then multiplied by the length of the timestep, to produce the temperature correction applied to each point within the mixed layer.

## Depth-varying temperature corrections == <a id="FcorrZ"></a>
*Required:* Optional for coupled and forced simulations.  Used if `L_FCORR_WITHZ=.TRUE.` <br />
*Location:* Controlled by `fcorrin_file` <br />
*Horizontal domain:* Equal to the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `z` | Depth | Yes | Yes | `NZP1` in `parameter.inc` | `z` | m | Negative below surface |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `fcorr` | Temperature corrections | No | Yes | N/A | `longitude`,`latitude`,`z`,`t` | W m^-3^ | Positive warms the ocean |
*Notes:* Depth-varying temperature corrections are four-dimensional fields that specify a vertical profile of corrections at each gridpoint and time.  At runtime, the value `fcorr` is divided by the product of the density and specific heat, then multiplied by the length of the timestep, to produce the temperature correction applied to each point within the mixed layer.  Corrections must be provided on the MC-KPP vertical grid; no interpolation is available.

## Depth-varying salinity corrections == <a id="ScorrZ"></a>
*Required:* Optional for coupled and forced simulations.  Used if `L_SFCORR_WITHZ = .TRUE.` <br />
*Location:* Controlled by `sfcorrin_file` <br />
*Horizontal domain:* Equal to the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `z` | Depth | Yes | Yes | `NZP1` in `parameter.inc` | `z` | m | Negative below surface |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `sfcorr` | Salinity corrections | No | Yes | N/A | `longitude`,`latitude`,`z`,`t` | o/oo s^-1^ | Positive makes the ocean more saline |

## Depth-varying ocean temperature == <a id="OcnT"></a>
*Required:* Optional for coupled and forced simulations.  Required if relaxing ocean temperatures through `L_RELAX_OCNT` or if using isothermal detection routine (`L_NO_ISOTHERM = .TRUE.`). <br />
*Location:* Controlled by `ocnt_file` <br />
*Horizontal domain:* Equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `z` | Depth | Yes | Yes | `NZP1` in `parameter.inc` | `z` | m | Negative below surface |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `temperature` | Ocean temperatures | No | Yes | N/A | `longitude`,`latitude`,`z`,`t` | o/oo | Always positive |

## Depth-varying ocean salinity == <a id="OcnS"></a>
*Required:* Optional for coupled and forced simulations.  Required if relaxing ocean salinity through `L_RELAX_SAL` or if using isothermal detection routine (`L_NO_ISOTHERM = .TRUE.`). <br />
*Location:* Controlled by `sal_file` <br />
*Horizontal domain:* Equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `z` | Depth | Yes | Yes | `NZP1` in `parameter.inc` | `z` | m | Negative below surface |
| `t` | Time | Yes | Yes | User-specified | `t` | Days | Always positive |
| `salinity` | Ocean salinity | No | Yes | N/A | `longitude`,`latitude`,`z`,`t` | K or ^o^C | Obvious |

## Optical properties of seawater == <a id="Jerlov"></a>
*Required:* Optional for coupled and forced simulations.  Used if `L_JERLOV = .TRUE.` <br />
*Location:* Controlled by `paras_file` <br />
*Horizontal domain:* Equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `jerlov` | Jerlov water type | No | Yes | N/A | `longitude`,`latitude` | None | Range: 1 to 5 (see below) |
*Notes:* If not specified, a water type of IB is assumed everywhere.  The possible values of `jerlov` are:

| Value | Water type from Jerlov (1976) |
| ----- | ----- ---- ---- ------ ------ |
| 1 | I  |
| 2 | IA |
| 3 | IB |
| 4 | II |
| 5 | III |

## Surface forcing data == <a id="Fluxes"></a>
*Required:* Required for forced simulations; not used for coupled simulations.  Used if `L_FLUXDATA=.TRUE.` The surface wind stress curl is required only if `L_EKMAN_PUMP=.TRUE.` <br />
*Location:* Controlled by `forcing_file` <br />
*Horizontal domain:* Equal to the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `time` | Time | Yes | Yes | User-specified | `time` | Days | Always positive |
| `swf` | Net shortwave radiation | No | Yes | N/A | `longitude`,`latitude`,`time` | W m^-2^ | Positive from atmosphere to ocean |
| `lwf` | Net longwave radiation | No | Yes | N/A | `longitude`,`latitude`,`time` | W m^-2^ | Positive from atmosphere to ocean |
| `shf` | Sensible heat flux | No | Yes | N/A | `longitude`,`latitude`,`time` | W m^-2^ | Positive from atmosphere to ocean |
| `lhf` | Latent heat flux | No | Yes | N/A | `longitude`,`latitude`,`time` | W m^-2^ | Positive from atmosphere to ocean |
| `precip` | Precipitation | No | Yes | N/A | `longitude`,`latitude`,`time` | mm s^-1^ | Positive definite |
| `taux` | Zonal surface windstress | No | Yes | N/A | `longitude`,`latitude`,`time` | N m^-2^ | Positive westerly |
| `tauy` | Meridional surface windstress | No | Yes | N/A | `longitude`,`latitude`,`time` | N m^-2^ | Positive southerly |
| `curl_tau` | Surface windstress curl | No | Yes | N/A | `longitude`, `latitude`, `time` | N m^-2^ | Positive cyclonic in Northern Hemisphere |

## Non-solar heat flux relaxation coefficient == <a id="Nonsolar"></a>
*Required:* Optional for forced or coupled simulations.  Used if `L_FCORR_NSOL=.TRUE.` <br />
*Location:* Controlled by `fcorr_nsol_file` <br />
*Horizontal domain:* Equal to or greater than the MC-KPP domain <br />
*File structure:*

| netCDF name | Description | Dimension | Variable | Length (for dimensions) | Dimensions (for variables) | Units | Convention |
| ------ ---- | ----------- | --------- | -------- | ------ ---- ----------- | ---------- ---- ---------- | ----- | ---------- |
| `longitude` | Longitude | Yes | Yes | >= `NX` in `parameter.inc` | `longitude` | ^o^ | Positive east |
| `latitude` | Latitude | Yes | Yes | >= `NY` in `parameter.inc` | `latitude` | ^o^ | Positive east |
| `fcorr_nsol_coeff` | Non-solar heat flux relaxation coefficient | No | Yes | N/A | `longitude`, `latitude` | W m^-2^ K^-1^ | Positive reduces heat flux for warm biases in SST |
