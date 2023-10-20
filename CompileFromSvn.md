# Compiling MC-KPP from source

There are several reasons why you may need to compile the MC-KPP code from scratch:
 * You want to change the number of horizontal or vertical points in the model
 * You want to alter the source code
 * You want to conduct forced experiments
 * You want to conduct coupled experiments with an atmospheric model other than the MetUM

This page describes how to obtain a copy of the MC-KPP source code, alter the number of horizontal and vertical points in the model and compile MC-KPP for both coupled and forced experiments.

## Obtain the MC-KPP source code

MC-KPP is contained in a subversion repository.  To download the latest copy of the MC-KPP source code (called the trunk), change to the directory on your machine into which you want to download the code and issue the command
  ```
  svn co https://puma.nerc.ac.uk/svn/KPP_ocean_svn/KPP_ocean/trunk
  ```

If you want to download a particular tagged version -- see [source:KPP_ocean/tags the list of possibilities] -- then issue the command
  ```
  svn co https://puma.nerc.ac.uk/svn/KPP_ocean_svn/KPP_ocean/tags/[tag_name]
  ```

## Change the number of horizontal or vertical points

The numbers of horizontal and vertical points in the model are specified at compile time.  They are contained in the file `parameter.inc.[res]`, where `[res]` is the horizontal resolution (see [source:KPP_ocean/trunk/parameter.inc.n96 parameter.inc.n96] for an example).  Several MetUM-specific horizontal resolutions are already defined in the trunk.  To use an existing resolution, but change the number of points, edit the corresponding file.  To define a new resolution, copy an existing `parameter.inc.[res]` file to a new file.  You may need to alter the following parameters:


| *Parameter* | *Description* |
| ----------- | ------------- |
| `NZ` | Number of vertical interfaces; the number of points is `NZ`+1 (e.g., for 100 vertical points specify `NZ=99`) |
| `NX` | Number of MC-KPP horizontal points in the X (longitude) direction |
| `NY` | Number of MC-KPP horizontal points in the Y (latitude) direction |
| `NX_GLOBE` | Number of global horizontal points in the X (longitude) direction |
| `NY_GLOBE` | Number of global horizontal points in the Y (latitude) direction |

*Note:* The MC-KPP horizontal domain must be a rectangle of `NX` x `NY` points.  You can use the land/sea fraction and the coupling weights to stop MC-KPP from running at particular points inside this rectangular domain; see the information in AncillaryFiles and NamelistOptions.  The rectangular domain specified by `NX` and `NY` should circumscribe all coupled ocean points in your simulation.

*Note:* `NX`, `NY`, `NX_GLOBE` and `NY_GLOBE` are defined at multiple points in the file, surrounded by `#ifdef` statements.  The `#ifdef` statements are C pre-processor statements that refer to the various configurations in which MC-KPP can be built.  You need to change the values for the configuration that you wish to run, as follows:


| *Build configuration* | *Description* |
| ------ -------------- | ------------- |
| `#ifdef CFS` | Supports the NCEP Coupled Forecasting System |
| `#ifdef OASIS2` | Supports HadAM3 (MetUM with "old dynamics") for HadKPP |
| `#ifdef OASIS3` | Supports MetUM (MetUM with "new dynamics" and EndGAME) for [wiki:MetUM-GOML MetUM-GOML] |
| `#else` | Supports forced configurations (data atmosphere) |

## Compiling MC-KPP

When you have configured your `parameter.inc.[res]` file correctly, copy it to `parameter.inc`.  The MC-KPP repository deliberately does not contain a `parameter.inc` file, to force you to copy a file to that name to compile the model (and hence think about the horizontal and vertical grids).
  ```
  cp parameter.inc.[res] parameter.inc
  ```

MC-KPP is compiled using a Makefile.  Several example Makefiles are provided for systems on which the model is typically used:


| *Makefile* | *Platform* | *Operating System* | *Compiler* | *Comments* |
| ---------- | ---------- | ---------- ------- | ---------- | ---------- |
| `Makefile.linux_cray` | ARCHER XC30 | Linux | Cray | See [ARCHER-specific](#ARCHER) compilation instructions below |
| `Makefile.linux_gfortran` | Most Linux desktops and laptops | Linux | GFortran (part of GNU GCC) | |
| `Makefile.linux_gfortran_reading` | University of Reading Linux servers | Linux | GFortran | |
| `Makefile.linux_pathscale` | HECToR | Linux | Pathscale | Deprecated as HECToR now out of service |
| `Makefile.macosx_gfortran` | Apple | OS X | GFortran (installed via XCode) | May not be up to date |
| `Makefile.solaris_sunstudio` | University of Reading Sun servers | Solaris | Sun Studio | May not be up to date |

If your platform is not supported or is out of date, you will need to copy and edit one of the existing Makefiles.  The key variables you need to consider are:


| *Variable* | *Description* |
| ---------- | ------------- |
| `F90` | Name of your Fortran compiler |
| `CPP` | Name of your C pre-processor (usually `cpp`) |
| `F90_FLAGS` | Compilation flags for your Fortran compiler |
| `OASIS2_LIB` | Compiler flags required to link OASIS2 libraries (for OASIS2 coupled models only) |
| `OASIS3_MODDIR` | Directory containing OASIS3 models (for OASIS3 coupled models only) |
| `OASIS3_LIB` | Compiler flags required to link OASIS3 libraries (for OASIS3 coupled models only) |
| `NCDF_LIB` | Compiler flags required to link netCDF libraries |
| `NCDF_INC` | Compiler flags required to include netCDF header files |
| `MPI_LIB` | Compiler flags required to link MPI libraries (for coupled models only) |
| `MPI_INC` | Compiler flags required to include MPI header files (for coupled models only) |
| `CFS_LIB` | Compiler flags required to link CFS libraries (for CFS coupled model only) |

Compiler flags must be specified for
 * Processing by a C pre-processor
 * Desired optimization level (e.g., `-O2`)
 * Default double-precision for all variables declared `REAL` (equivalent to `KIND=8`)
 * Assumed fixed-format (F77 style) for all `.F` files

When you have found, or edited, the correct Makefile for your system, you are ready to build the model.  MC-KPP can be built for one of the following targets:


| *Build target* | *Description* |
| ------ ------- | ------------- |
| `forced` | Forced mode (data atmosphere) |
| `cfs_coupled` | Coupled to the NCEP Coupled Forecast System |
| `oasis2_coupled` | Coupled to OASIS 2.4.5 (for MetUM with "old dynamics", such as HadAM3) |
| `um78_coupled` | For MetUM simulations with UM version 7.8 (MetUM-GOML1, GA3.0 atmosphere) using OASIS 3.2.4 |
| `um85_coupled` | For MetUM simulations with UM version 8.5 (MetUM-GOML2, GA6.0 atmosphere) using OASIS 3.3 |

Build the model using
  ```
  make -f [Makefile] [target]
  ```
where `[Makefile]` is the name of the Makefile you chose/created above, and `[target]` is the build target you chose from the table above.  If you are building the model on ARCHER, or another machine where libraries are loaded through modules, you must first load the netCDF module
  ```
  module load netcdf
  ```
unless this is loaded automatically when you login.

Your executable will be built in the same directory as the source code; it will be called `KPP_ocean`.

## Platform-specific compilation instructions

## ARCHER == <a id="ARCHER"></a>

On ARCHER, you need to load the same compilation environment (modules) used to compile the Unified Model, or else MC-KPP will fail to build and link correctly.  Before you compile the model, run the following commands from your terminal:

  ```
  loadcomp cce
  ```
This runs the NCAS CMS `loadcomp` script that loads the modules required to compile the UM with the Cray compiler (cce).  The command above assumes that you have set up your `.profile` file on ARCHER as instructed by CMS, so that $UMDIR/bin is in your path.

You also need to make sure that the correct `cray-netcdf` module is loaded:

  ```
  module swap cray-netcdf cray-netcdf/4.3.2
  ```

There are several versions of the `Makefile.linux_cray` makefile, to correspond with various builds of the OASIS coupler.  Nick occasionally has to recompile OASIS to maintain compatibility with the ARCHER software development environment.  The current ARCHER Makefile is `Makefile.linux_cray-20160811`.  Please use this version unless instructed otherwise.

## Re-compiling the model

If you need to change the horizontal or vertical grid again, or build for a different target, you must first clean the MC-KPP build to force a complete re-compilation of the model.  Note that this *will delete* the `KPP_ocean` executable from the build directory, so please copy it to a different name if you want to save it.  To clean the build, issue
  ```
  make -f [Makefile] clean
  ```

*Note:* Because it rather time-consuming to re-compile the model each time you want to change the number of horizontal or vertical points, it is worth keeping your `KPP_ocean` executables and giving them descriptive names, such as `KPP_ocean.30N-30S` for an executable configured for tropics-wide coupling.
