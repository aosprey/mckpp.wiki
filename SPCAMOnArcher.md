# Notes for SPCAM on ARCHER

Nick's notes on building and running SPCAM on ARCHER

configure command:
  ```
    ./configure_mmf -spmd -smp -dyn sld -res 64x128 -pcols 8 -nlev 30 -cam_bld ~/src/cam3_sp/bld_sp -cam_exedir ~/src/cam3_sp \
  -nc_inc ${NETCDF_DIR}/inc -nc_lib ${NETCDF_DIR}/lib -mpi_inc ${CRAY_MPICH2_DIR}/include -mpi_lib ${CRAY_MPICH2_DIR}/lib -test \
  -fc ftn -cc cc -fflags "-em -hflex_mp=intolerant -s real64 -I. -I$(ESMF_BLD)/lib/libO/linux_pgi -I$(ESMF_BLD)/mod/modO/linux_pgi"
  ```

add to Makefile in Linux section:
  ```
  ifeq ($(USER_FC),ftn)
    ESMF_ARCH=linux_pgi
    FC := $(USER_FC)
    CC := $(USER_CC)
    mod_path := -I$(ESMF_LIB)/$(ESMF_ARCH) -I $(MOD_NETCDF) -L$(ESMF_LIB)/$(ESMF_ARCH)
    FFLAGS := $(cpp_path) $(mod_path) -DLINUX
   endif
  ```

ESMF base_variables for linux_pgi
  ```
  C_CC      = cc
  C_FC      = ftn
  C_FC_MOD  = -hnoomp -s real64 -em -hflex_mp=intolerant -I . -I/home/n02/n02/pappas/src/cam3_sp/models/atm/cam/bld/esmf/lib/libO/linux_pgi -I
  C_CLINKER = cc
  C_FLINKER = ftn
  ```

## Timing tests

Cray compiler, default optimization, 64x128 horizontal grid, 30 pressure levels


| *Cores* | *MPI tasks* | *OpenMP threads* | *pcols setting* | *Minutes per day* | *Core-minutes per day* |
| ------- | ---- ------ | ------- -------- | ------ -------- | -------- --- ---- | ------------- --- ---- |
| 96  | 48 | 2 | 8  | 5.1 | 489.6 |
| 192 | 48 | 4 | 8  | 2.7 | 518.4 |
| 192 | 48 | 4 | 32 | 2.6 | 499.2 |
| 192 | 64 | 3 | 8  | 2.2 | 422.4 |
| 144 | 60 | 2 | 8  | 4.0 | 576.0 |
