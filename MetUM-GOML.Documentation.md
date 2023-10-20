# Documentation for MetUM-GOML

These pages describe how to setup and run a MetUM-GOML coupled simulation.  These pages are under construction; the instructions are subject to change.  Please refer back to these pages regularly, as the MetUM-GOML model is under construction and may change without notice.  Only basic instructions are included here.  If you want to do something more complex, you should contact [mailto:n.p.klingaman@reading.ac.uk Nick Klingaman].

Other useful pages:
 * NamelistOptions - A complete list of MC-KPP namelist options with accompanying descriptions
 * DiagnosticList - A complete list of MC-KPP output diagnostics, including the order in which you must specify the diagnostics in the namelist!
 * [wiki:MetUM-GOML/CouplingDomains CouplingDomains] - A list of supported MetUM-GOML coupling domains on ARCHER, with relevant scripts, executables and ancillary files for each.  You are free to define your own coupling domain, of course (instructions are coming soon)!
 * AncillaryFiles - A complete list of the ancillary files that provide initial and boundary conditions to MC-KPP (e.g., coupling weights, temperature and salinity corrections, reference SSTs and sea ice).
 * CompileFromSvn - Instructions on how to compile and build the MC-KPP model from source.  You must build from source if you need to change the number of horizontal or vertical points in the model, for example because you are defining a coupling domain that is different from the list of supported [wiki:MetUM-GOML/CouplingDomains coupling domains].

To Do:
 * Instructions for ConvertingJobs
 * List of KnownIssues

## Example MetUM-GOML UMUI jobs

We have example MetUM-GOML UMUI jobs available on puma for certain versions and resolutions.  These jobs all work on the ARCHER supercomputer.  We recommend that you use one of these as a baseline, as it is not trivial to convert an existing MetUM-GA job to a MetUM-GOML job.  Instructions for converting GA to GOML are coming soon.


| Job ID | MetUM-GOML version | MetUM GA version | UM version | Resolution | Owner | Comments |
| --- -- | ---------- ------- | ----- -- ------- | -- ------- | ---------- | ----- | -------- |
| xjgxg  | 1.0 | 3.0 | 7.8 | N96L85 | swr05npk (Nick) | Set for six-month runs |
| xjgxh  | 1.0 | 3.0 | 7.8 | N216L85 | swr05npk (Nick) | Set for six-month runs |
| xjhwb  | 1.0 | 3.0 | 7.8 | N216L85 | swr05npk (Nick) | Better suited for climate jobs than xjgxh |
| xjgxi  | 1.0 | 3.0 | 7.8 | N512L85 | swr05npk (Nick) | Set for six-month runs |
| xjhva  | 2.0 | 6.0 | 8.5 | N96L85 | swr05npk (Nick) | Uses ENDGAME dynamical core |

We also have example MetUM-GA jobs with scientific settings that are identical to the example jobs above, except without air-sea coupling (of course).  If you want to run a MetUM-GA companion job to your MetUM-GOML simulation, we recommend that you start with these jobs.


| Job ID | MetUM GA version | UM version | Resolution | Owner | Comments |
| --- -- | ----- -- ------- | -- ------- | ---------- | ----- | -------- |
| xilam  | 3.0 | 7.8 | N96L85 | l.c.hirons (Linda) | Companion for MetUM-GOML1 N96L85 |
| xjhwe  | 3.0 | 7.8 | N216L85 | swr05npk (Nick) | Companion for MetUM-GOML1 N216L85 |

You will need to copy and edit these jobs to meet your requirements, including changing relevant usernames and paths and adapting the STASH list to your needs.

## Setting up the MC-KPP mixed-layer ocean model on ARCHER

All MC-KPP settings exist outside the UMUI.  You must set these up manually on ARCHER by modifying a set of shell scripts and namelists.  These instructions assume that you are not changing the number of MC-KPP horizontal or vertical points from one of the standard [wiki:MetUM-GOML/CouplingDomains supported domains] that already exist.  If you do need to change the number of horizontal or vertical points, you will need to rebuild the MC-KPP executable.  In that case, please complete the instructions in CompileFromSvn first, then return here when you have your new executable.

 1. *Setting up your ARCHER paths* - We recommend that you create the following directory structure on ARCHER, under your `/work/n02/n02/[username]` directory.  You need to do this only for the first MetUM-GOML simulation that you run.
   * `hadgem3-kpp`
     * `hadgem3-kpp/setup_scripts`
     * `hadgem3-kpp/kpp_namelists` <br /><br />
 1. *Creating your UM run directory* - If the run directory for your UM experiment -- sometimes called $DATAM in the UMUI -- does not already exist, you will need to create it.  For new simulations, the run directory will not exist.  The path is up to you, but it must match $DATAM in the UMUI.  The most common path is `/work/n02/n02/[username]/um/[runid]/dataw`. <br /><br />
 1. *The MC-KPP namelist* - The MC-KPP namelist is called `3D_ocn.nml`.  The namelist options control all of the scientific settings in MC-KPP, including the coupling domain; define the files that hold various boundary conditions, such as the temperature and salinity corrections; and manage the diagnostic output from the model.  There are so many namelist options that they are contained on [NamelistOptions their own page].
    a. There are example namelists available in `/work/n02/n02/pappas/hadgem3-kpp/kpp_namelists`.  All of the namelists are called `3D_ocn.nml.[runid]`.
    a. Find an example namelist for a job that is close to the one you want to run, then copy it your hadgem3-kpp/kpp_namelists directory.  See the full SimulationList to find a job that suits you.
    a. Alter any NamelistOptions that are necessary for the experiment that you want to run.  In particular, make sure that the `startt` and `finalt` options are set correctly for your UM simulation:
       * `startt` refers to the starting day of your first UM job step (your NRUN).  MC-KPP assumes that 0 is the first of January.  If your simulation starts on 1 December, for example, then you should set `startt` to 00330.0 (assuming you are using the 360-day UM calendar).  If you are running a restart simulation, `startt` must agree with the time defined in your MC-KPP restart file.
       * `finalt` refers to the day at the end of your first UM job step.  Again, MC-KPP assumes that 0 is the first of January.  Note that `finalt` is defined as the number of days elapsed since 1 January of the first year of your simulation.  If your job runs 400 days in one step and starts on 1 December, then you should set `finalt` to 00730.0.
       * `startt` and `finalt` must be five digits, followed by a decimal point, followed by a sixth digit.  Specify 0 as "00000.0".  And yes, this means that we are limited to simulations shorter than 100,000 days in total.
    a. Change the name of the namelist to `3D_ocn.nml.[runid]` <br /><br />
 1. *The MC-KPP setup script* - The MC-KPP setup script creates symbolic links to necessary AncillaryFiles and copies the MC-KPP executable and namelist files to the UM run directory.
    a. There are example setup scripts available in `/work/n02/n02/pappas/hadgem3-kpp/setup_scripts` for various types of experiments.  It will be easiest if you find one that is close to the type of experiment that you want to run.  The setup scripts are named in the form `setup_hadgem3-kpp_run_vn[UM version]_[coupling domain]_[resolution]_ocnS[15d/clim]_ocnT[15d/clim].ksh`.  The "15d" scripts are for simulations that compute temperature and salinity corrections; the "clim" scripts are for simulations that impose temperature and salinity corrections.  You can also see the [wiki:MetUM-GOML/CouplingDomains CouplingDomains] page to see a list of existing setup scripts and namelists organised by coupling domain.
    a. Copy your chosen example setup script to your `hadgem3-kpp/setup_scripts` directory.
    a. In the setup script, change the `namelist`, `exec_dir` and `run_dir` variables to point to the relevant UM directories in your space.  Do not delete the `$1` environment variable in these paths; it expands to [runid] when the script is run.
       * `namelist` refers to the directory containing the MC-KPP namelists.  This should be `/work/n02/n02/[username]/hadgem3-kpp/kpp_namelists/3D_ocn.nml.$1`
       * `exec_dir` refers to the directory where the UM scripts are built.  This is typically `/work/n02/n02/[username]/um/dataw/$1/bin`
       * `run_dir` refers to the directory where the UM produces its diagnostic output ($DATAM in the UMUI).  This is typically `/work/n02/n02/[username]/um/$1/dataw`.
    a. If you have compiled your own MC-KPP executable (e.g., if you have changed the MC-KPP horizontal or vertical domain), then you will need to specify the path to this executable as `executable` near the top of the script.
    a. Alter the paths to any of the AncillaryFiles that are necessary for the experiment that you want to run.  The paths to the ancillary files are defined under the comment that says "Make symbolic links in the run directory".  Comments are included to help you find the correct file.  If you have many files to change, you might want to define the directory that contains these as a separate environment variable, similar to `ancil_dir`.  Do not overwrite `ancil_dir`, however, as the other ancillary files depend on this being set correctly.
    a. Run the setup script using
  ```
  [setup_script] [runid] xgspf
  ```
    The `xgspf` argument is the run identifier to use for the initial values of the atmospheric surface fluxes.  It is currently the only possible value of that argument.  If you create a new dataset of initial surface fluxes, then you will need to alter this argument and the corresponding path to the initial-flux file in the setup script.
    Make sure that the script completes successfully.  If it fails to find a file, you will receive an error message and the script will stop.
    a. If you have any other simulations that use the same MC-KPP configuration, you can set them up by running the same script again, but with a different [runid].

## Submitting your UMUI job

Before you submit your UMUI job, ensure that the following are set:

 1. The first time you submit a new MetUM-GOML UMUI job, you must compile the UM scripts.  You can do this by enabling
  ```
  Model Selection -> Compilation and Run Options -> UM Scripts Build -> Enable build of UM scripts
  ```
 After the first submission, assuming the scripts build successfully (see `/work/n02/n02/[username]/um/dataw/[runid]/bin`), you should disable this option.  Leaving it enabled will force your job to run an additional compilation step, which will cause your queue times to be longer than necessary.
 1. Ensure that you are using the correct UM executables for MetUM-GOML, or for MetUM-GA if you are performing a companion simulation. These are
   * For MetUM-GOML1: `/work/n02/n02/pappas/um/xgspt/bin/ga30_kpp_noomp_bigproc.exe`
   * For MetUM-GA3 companion experiments: `/work/n02/n02/pappas/um/xgspt/bin/ga30_noicereset.exe`
   * For MetUM-GOML2 : `/work/n02/n02/pappas/um/dataw/xjhva/bin/goml2_ga6_eg_20160403.exe`<br />*Do not use any executables other than those listed above; they will not produce correct results.  Contact Nick if you think you need to compile your own executables.*
 1. If you are running a job with multiple steps (i.e., an NRUN and a CRUN), then ensure that each step runs for the same length of model time.  This will make your life much easier.  Ensure that this length of time is the same as that which you specified using the `startt` and `finalt` options in the MC-KPP namelist file.
 1. Save, process and submit your job!

## During the simulation

MetUM-GOML will produce diagnostic output in the $DATAM directory defined in the UMUI.  Normally this is `/work/n02/n02/[username]/um/[runid]/dataw.

MetUM-GOML also produces a history file, which it uses to keep track of the current time in the simulation.  This file is called `KPPocean.hist`; it is located in the same directory as the diagnostic output.  For continuation runs, the `start_time` and `end_time` must be correct for the next step in the simulation.

## If your simulation crashes

If your NRUN does not complete successfully, you must delete the `KPPocean.hist` history file in your run directory, before you resubmit your UMUI job.  This is because the time-keeping scripts in MetUM-GOML assume that if this file exists, the job is a continuation run.  MC-KPP will then attempt to find the correct ocean restart file, which of course will not exist because the previous simulation crashed.  The simulation will then crash again.  We would like to improve this behaviour, but for now, you must delete your history file before resubmitting your job.

If your CRUN does not complete successfully, you must ensure that the `KPPocean.hist` history file has the correct `start_time` and `end_time` for the next job step, before you resubmit your UMUI job.  The correct `start_time` is not necessarily the same as the start time of the job step that crashed.  Often the UM will attempt to restart from an intermediate atmospheric restart dump, if one exists.  MC-KPP has no way to know the time in the atmospheric model, and bad things will happen if MC-KPP and the UM get out of sync.  The best way to determine the correct `start_time` is to open the last restart file (usually `[runid]a.da*`) in xconv, note the date, and convert the date to the correct format for MC-KPP (the number of days elapsed since 1 January of the first year of your simulation).  This is a bit of a black art, so feel free to contact Nick if you get confused.

