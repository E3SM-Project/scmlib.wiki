# Input Data

**Initial Condition**: The initial condition file needed (72L Eulerian dynamical core) is installed on most commonly run machines (i.e. NERSC, LC, Anvil, etc).  Should you run on a different machine where this file is not installed, this file has been uploaded to the E3SM input data server and should automatically download upon case submission.

**Prescribed Aerosol**: If running with the prescribed aerosol specification option then you will also need access to the MAM4 72L prescribed aerosol file.  This is also installed on most commonly run machine, else this file is on the E3SM input data server.

# Compile, Configure, and Run the E3SM SCM:

To compile, configure, and run the E3SM SCM, your best resource to get started is to examine one of the run scripts for a verified case on this page. Please clone the E3SM-Project/scmlib repo to obtain the scripts.  Note that the E3SM SCM scripts will do the compile, configuration, and running steps for you.  

**Compile**: Thus far the E3SM SCM has been tested and verified to work on NERSC, Anvil, and Livermore Computing machines (specifically quartz and Syrah).  The SCM should work on any supported (or commonly run) E3SM machine.    However, contact Peter Bogenschutz (bogenschutz1-at-llnl.gov) should you have troubles getting running on a specific machine.

**Configure**: SCM cases should include "-scam" in the CAM configure options.  The run scripts on this page set all the necessary configure options to run SCM with E3SMv1 atmosphere.  

# Add a Case

This site contains a case library with many cases for the user to choose from.  Should you have a case you would like to run that is not included in this library, we recommend starting with one of the run scripts for a verified case as a template.  The case specific information of the script that will need to be changed are: 1) the IOP file, 2) Aerosol specification type (either constant droplet, observed aerosols, or prescribed aerosols), and 3) directly below "END USER DEFINED SETTINGS" the block of the script entitled "Case specific information kept here" will need to be modified for the specific case. 

When you have a case working that you are willing to share with the community, let us know!