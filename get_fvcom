## Getting FVCOM

FVCOM is hosted by the University of Massachusetts – Dartmouth (UMASS-D) in collaboration with Dr. R. Beardsley at the Woods Hole Oceanographic Institution. The [[http://fvcom.smast.umassd.edu/fvcom|FVCOM website]] contains a [[http://fvcom.smast.umassd.edu/wp-login.php?action=register|registration form]] which must be completed before the source code is available for download.

  * [Compiling FVCOM](Source:compile_fvcom)
  * [FVCOM manual](Source:fvcom_manual)
  * [Read the code](Source:read_the_code)

#### Intel Fortran compatibility issues

With Intel Fortran compiler versions 15 and above, the behaviour of pointers has changed and FVCOM experiences problems in some FVCOM modules. To date (2016-10-25), FABM has problems when reading boundary data for ERSEM. Other identified problems appear when running the nesting output (`NCNEST`). The problems manifest as FVCOM 'hanging' whilst utilising 100% of the CPU(s).

This has been fixed in FVCOM 4.0 (it is to do with initialising pointers) but that change has not been backported to FVCOM 3.x.