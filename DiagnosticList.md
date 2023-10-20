# List of MC-KPP output diagnostics

MC-KPP output diagnostics are grouped into two categories: those that vary with depth (called VAROUTS in the code and various namelist options) and those that do not (called SINGOUTS).  All diagnostics can be output as (a) instantaneous values, (b) time means and/or (c) maxima and minima over a specified window.  The output frequencies can vary by diagnostic.  For more information, see the `NAME_OUTPUT` group in [[NamelistOptions]].

These tables list the diagnostics available.  Note that in the MC-KPP namelist, the options for output diagnostics must be specified *in the same order as they are listed here.*  Keep this page available as a reference while you define your experiments.

You can find a similar list of diagnostics in the source code in the file `output.com`.

## Depth-varying diagnostics (VAROUTS)

| *Number* | *Diagnostic* | *Units* | *Description* |
| -------- | ------------ | ------- | ------------- |
| 1 | U | m s^-1^ | Zonal current |
| 2 | V | m s^-1^ | Meridional current |
| 3 | T | ^o^C | Temperature |
| 4 | S | o/oo | Salinity |
| 5 | B | m s^-2^ | Buoyancy |
| 6 | wu | m^2^ s^-2^ | Turbulent zonal velocity flux |
| 7 | wv | m^2^ s^-2^ | Turbulent meridional velocity flux |
| 8 | wT | ^o^C m s^-1^ | Turbulent temperature flux |
| 9 | wS | o/oo s^-1^ | Turbulent salinity flux |
| 10 | wB | m^2^ s^-3^ | Turbulent buoyancy flux |
| 11 | wT,,nt,, | ^o^C m s^-1^ | Non-turbulent temperature flux |
| 12 | difm | m^2^ s^-1^ | Diffusion coefficient for momentum |
| 13 | dift | m^2^ s^-1^ | Diffusion coefficient for temperature |
| 14 | difs | m^2^ s^-1^ | Diffusion coefficient for salinity |
| 15 | rho | kg m^-3^ | Density |
| 16 | cp | J kg^-1^ ^o^C^-1^ | Specific heat capacity |
| 17 | scorr | o/oo s^-1^ | Salinity correction (in flux-correction form) |
| 18 | Rig | None | Local Richardson number (debugging diagnostic) |
| 19 | dbloc | None | Delta buoyancy used in calculation of Rig (debugging diagnostic) |
| 20 | shsq | None | Shear-squared terms used in calculation of Rig (debugging diagnostic) |
| 21 | tinc_fcorr | K timestep^-1^ | Temperature increment from imposed corrections (if using `L_FCORR_WITHZ`) |
| 22 | ocnTcorr | K s^-1^ | Temperature correction (in flux-correction form) |
| 23 | sinc_fcorr | o/oo timestep^-1^ | Salinity increment from imposed corrections (if using `L_SFCORR_WITHZ`) |
| 24 | tinc_ekadv | K timestep^-1^ | Temperature increment from vertical Ekman advection (if using `L_EKMAN_PUMP`) |
| 25 | sinc_ekadv | o/oo timestep^-1^ | Salinity increment from vertical Ekman advection (if using `L_EKMAN_PUMP`) |

## Single-level diagnostics (SINGOUTS)

| *Number* | *Diagnostic* | *Units* | *Description* |
| -------- | ------------ | ------- | ------------- |
| 1 | hmix | m | Diagnosed mixed-layer depth |
| 2 | fcorr | W m^-2^ | Single-level mixed-layer temperature correction (from `L_FCORR`) |
| 3 | taux_in | N m^-2^ | Zonal wind stress input from file or coupler (debugging diagnostic) |
| 4 | tauy_in | N m^-2^ | Meridional wind stress input from file or coupler (debugging diagnostic) |
| 5 | solar_in | W m^-2^ | Shortwave radiation input from file or coupler (debugging diagnostic) |
| 6 | nsolar_in | W m^-2^ | Non-shortwave radiation (longwave + latent + sensible) input from file or coupler (debugging diagnostic) |
| 7 | PminusE_in | mm s^-1^ | Net freshwater (precipitation - evaporation) input from file or coupler (debugging diagnostic) |
| 8 | cplwght | unitless | The coupling weight used in the simulation (debugging diagnostic) |
| 9 | freeze_flag | unitless | The fraction of points at which the temperature was reset to -1.8C (if using `L_NO_FREEZE`) |
| 10 | isotherm_flag | unitless | Flag for the isothermal-detection routine (1 = triggered; if using `L_NO_ISOTHERM`) |
| 11 | dampu_flag | unitless | Number of vertical points at which non-linear zonal current damping was triggered (if using `L_DAMP_CURR`) |
| 12 | dampv_flag | unitless | Number of vertical points at which non-linear meridional current damping was triggered (if using `L_DAMP_CURR`) |
| 13 | fcorr_nsol | W m^-2^ | Restoring term for non-solar heat flux, based on difference between model SST and target SST climatology (if using `L_FCORR_NSOL`) |
| 14 | hekman | m | Diagnosed depth of Ekman layer |
| 15 | runoff_incr | kg m^-2^ s^-1^ | Increment to surface freshwater flux from river runoff (if using `L_DIST_RUNOFF`) |
