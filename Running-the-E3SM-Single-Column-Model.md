# Input Data

**Initial Condition**: The initial condition file needed (72L Eulerian dynamical core) is installed on Edison, Anvil, and select Livermore Computing machines (Cab and Syrah).  Should you run on a different machine where this file is not installed, it can be obtained from the E3SM SVN inputdata server (atm/cam/inic/gaus/cami_0000-09-01_64x128_L72_c031210.nc).

**Prescribed Aerosol**: If running with the prescribed aerosol specification option then you will also need access to the MAM4 72L prescribed aerosol file.  This is also installed on Edison, Anvil, and select Livermore Computing machines.  Should you need this file, it can be obtained from the E3SM SVN input server (atm/cam/chem/presc_aero/mam4_0.9x1.2_L72_2000clim_c170323.nc).

# Compile, Configure, and Run the E3SM SCM:

To compile, configure, and run the E3SM SCM, your best resource to get started is to examine one of the run scripts for a verified case on this page. 

**Compile**: Thus far the E3SM SCM has been tested and verified to work on Edison, Anvil, and Livermore Computing machines (specifically Cab and Syrah).  The SCM should work on any E3SM supported machine.  We plan to test/verify that the model works on more machines in the near future.  However, contact Peter Bogenschutz (bogenschutz1-at-llnl.gov) should you have troubles getting running on a specific machine.

**Configure**: SCM cases should include "-scam" in the CAM configure options.  In addition, the grid should be set to T42_T42.  Currently, the E3SM SCM can ONLY be run with the Eulerian dynamical core.  Note that there are plans to remove this dy-core dependency in the near future.  The run scripts on this page set all the necessary configure options to run SCM with E3SMv1 atmosphere. 

**Run**: The E3SM SCM run scripts include the option of submitting to the machine queue.  Note that since the E3SM SCM uses negligible computational resources, it is more efficient to run interactively (if allowed on your machine).  To avoid submitting to the queue set submitrun to "false" at the top of your run_acme_scm script.  To ensure a successful run you should point your script to a valid IOP file containing the forcing for your case.  If running with the prescribed or observed aerosol option, then you should also have access to the prescribed aerosol file for E3SM 72L model. 

# Add a Case

This site contains a case library with many cases for the user to choose from.  Should you have a case you would like to run that is not included in this library, we recommend starting with one of the run scripts for a verified case as a template.  The case specific information of the script that will need to be changed are: 1) the IOP file, 2) Aerosol specification type (either constant droplet, observed aerosols, or prescribed aerosols), and 3) directly below "END USER DEFINED SETTINGS" the block of the script entitled "Case specific information kept here" will need to be modified for the specific case. 

When you have a case working that you are willing to share with the community, let us know!