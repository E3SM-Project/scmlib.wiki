
# Background 

The goal of this page is to serve as a reference for running the E3SM SCM, in addition to serving as the library for the SCM cases. For each case below, a brief orientation to the case is given along with a description of why you may want to use it.  Links are then provided to an IOP file containing the input data needed to run the case along with a sample run script which configures, compiles, and runs that case.  For verified cases, output from the simulations we did which convinced us the simulation was performed correctly are also included for use as a sanity check that your implementation is performing as intended. 

**NOTE** that recent E3SM master (post May 11, 2017, commit: 43c24616cf3ce0d44d680ab816f0ad5e37e4ec67) should be used to run the E3SM SCM.  If not using E3SM git hooks, issue a 'git submodule update --init' when you update to the latest hash of master to get the new submodule (FATES). 

# Verified Cases

We have checked that the run script and IOP files for the cases below are free of obvious bugs and design flaws when run in E3SM.

## ARM95 - Deep Cumulus Convection 

**Overview**: This case is based on the IOP that took place in the Southern Great Plains (SGP) in July 1995, which covered a total of 30 days.  This is a convectively driven case [Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2) with a period that contained a wide range of summertime weather conditions.  The first segment of this case is dominated by local convection and frequent heavy precipitation, while the second segment was generally clear and hot.  The last segment of the case was affected by a large, convective complex with sustained precipitation. Data from this IOP formed the basis for the ARM/GCSS Case 1 SCM intercomparison by [Ghan et al. (2000)](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/1999JD900971). The forcing data was developed using the constrained variational analysis method described in [Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2) and [Zhang et al. (2001)](https://journals.ametsoc.org/doi/full/10.1175/1520-0493%282001%29129%3C0295%3AOAOAID%3E2.0.CO%3B2).

**Verification Notes:** This case is simulated with the expected behavior, with dry periods and segments of vigorous deep convection.

[ARM95 SCM Run Script](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_ARM95.csh)

## ARM97 Deep Cumulus Convection

**Overview**: This IOP occurred at the same SGP site as the ARM95 case in June and July of 1997.  Similar to the ARM95 case, this case also features several distinct periods characterized by a wide range of summertime weather conditions. Data from this IOP formed the basis for the ARM/GCSS case 3 SCM/CRM intercomparison by [Xie et al. (2002)](https://rmets.onlinelibrary.wiley.com/doi/pdf/10.1256/003590002320373229) and [Xu et al. (2002)](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1256/003590002321042117). The forcing data was developed using the constrained variational analysis method described in [Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2) and [Zhang et al. (2001)](https://journals.ametsoc.org/doi/full/10.1175/1520-0493%282001%29129%3C0295%3AOAOAID%3E2.0.CO%3B2).

**Verification Notes**: This case is simulated with the expected behavior, with dry periods and segments of vigorous deep convection. 

[ARM97 SCM Run Script](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_ARM97.csh)

## DYCOMS RF02 - Drizzling Subtropical Stratocumulus 

**Overview**: Research flight 2 of the second Dynamics and Chemistry of Marine Stratocumulus field campaign (hereafter DYCOMS RF02) sampled drizzling stratocumulus off the coast of California during the night of 11 July 1999.  Data from this flight formed the basis for a SCM intercomparison by [Wyant et al. (2007)](https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/2007JD008536) and an LES intercomparison by [Ackerman et al. (2009)](https://journals.ametsoc.org/doi/abs/10.1175/2008MWR2582.1).  This is a classic test case for microphysical processes in stratocumulus, which are a cloud regime that climate models traditionally struggle with and which are critical to the planetary energy budget.  

**Verification Notes**: Simulation is initialized with a stratocumulus layer that is maintained once simulation spins up.

[DYCOMS RF02 Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_DYCOMSrf02.csh)

## GATE - Tropical Atlantic Deep Convection

**Overview**: This case is based on the Global Atmospheric Research Program's Atlantic Tropical Experiment (GATE, [Houze and Betts 1981](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/RG019i004p00541)), who's goal was to improve basic understanding of topical convection and its role in the global atmospheric circulation.  This is a 20 day case that begins on 30 August 1974.  

**Verification Notes**: This case is simulated with the expected behavior.

[GATE Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_GATEIII.csh)

## MPACE-B - Mixed-Phase Stratocumulus 

**Overview**: The Mixed-Phase Arctic Cloud Experiment (MPACE, [Verlinde et al. 2007](https://journals.ametsoc.org/doi/abs/10.1175/BAMS-88-2-205)) sampled clouds over open ocean near Barrow, AK with the goal to collect observations to advance the understanding of the dynamics and microphysical processes in mixed-phase clouds.  Here we use the same forcing of that described in the intercomparison of [Klein et al. (2009)](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1002/qj.416), which represents a cold-air outbreak mixed-phase stratocumulus cloud. 

**Verification Notes**: The model simulates solid cloud cover for the duration of the run, with contributions from both cloud liquid and cloud ice

[MPACE-B Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_MPACEB.csh)

## RICO - Trade-wind cumulus 

**Overview**: Rain in Cumulus over the Ocean (RICO) was a field campaign that took place during November 2004 through January 2005 in the trades over western Africa ([Rauber et al. 2007 ](https://journals.ametsoc.org/doi/abs/10.1175/BAMS-88-12-1912)).  The main goal of the campaign was to measure processes related to the formation of rain in shallow cumulus and how precipitation modifies the structure and ensembles of trade wind clouds.  This case uses the same forcing and setup as that used in the RICO LES intercomparison study of [VanZanten et al. (2011) ](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2011MS000056).  RICO is a good test of maritime shallow convection, but since its forcing is a composite over many days, it is difficult to compare directly against observations.  

**Verification Notes**: After and initial spin-up period, the model simulates shallow clouds that are representative of a trade-wind cumulus regime.  However, the clouds are simulated with an oscillatory behavior which as been identified as a behavior by Xue et al. (2017, submitted) due to the interactions between CLUBB and the microphysics. 

[RICO Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_RICO.csh)

## TWP-ICE - Tropical Pacific Warm Pool Deep Convection 

**Overview**: This case is based on the Tropical Pacific Warm Pool International Cloud Experiment (TWP-ICE), which was an intense airborne measurement campaign conducted in the region near Darwin, Northern Australia in early 2006 with the goal to describe the properties of tropical cirrus and the convection that leads to their formation.  The IOP forcing file for this case begins on 17 January 2006 and is a 27 day case, and described in [Xie et al. (2010)](https://journals.ametsoc.org/doi/10.1175/2009JCLI3071.1).

**Verification Notes**: This case is simulated with the expected behavior.

[TWP-ICE Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_TWP06.csh)

## TOGA-COARE - Tropical Pacific Warm Pool Deep Convection 

**Overview**: This case is based on the tropical ocean - global atmosphere (TOGA) coupled ocean atmosphere response experiment (COARE), which was an IOP that took place from 1 November 1992 through 28 February 1993 in the western pacific warm pool to better understand the principle process responsible for coupling of the ocean and atmosphere.  The IOP forcing file for this case begins on 18 December 1992 and is a 22 day case.

[TOGA-COARE Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_TOGAII.csh)

## BOMEX - Trade Wind Cumulus 

**Overview**: This case is based on the Barbados Oceanographic and Meteorological Experiment (BOMEX) and represents a case of undisturbed trade wind cumulus under steady-state conditions.  The forcing for this case follows that of the LES intercomparison study of [Siebesma et al. (2003)](https://journals.ametsoc.org/doi/full/10.1175/1520-0469%282003%2960%3C1201%3AALESIS%3E2.0.CO%3B2).  The GCSS set-up for this case was run with no microphysics and this SCM run is configured to replicate that idealization. 

[BOMEX Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_BOMEX.csh)

## DYCOMS RF01 - Nonprecipitating Marine Stratocumulus 

**Overview**: Research flight 1 of the second Dynamics and Chemistry of Marine Stratocumulus field campaign (hereafter DYCOMS RF01) sampled sampled nonprecipitating marine stratocumlus under a strong inversion.  the forcing for this case follows that of the LES intercomparison study of [Stevens et al. (2005)](https://journals.ametsoc.org/doi/full/10.1175/MWR2930.1). The GCSS set-up for this case was run with no microphysics and this SCM run is configured to replicate that idealization. 

[DYCOMS RF01 Run Script](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_DYCOMSrf01.csh)

## ARM GCSS - Diurnal Cycle of Continental Shallow Convection 

**Overview**: This is a case that simulates the development of shallow cumulus convection over land at the ARM SGP site ([Brown et al. 2002](https://rmets.onlinelibrary.wiley.com/doi/pdf/10.1256/003590002320373210)) from 21 June 1997.  This is a good test case of shallow convection that is an unsteady case and more strong forced, compared to the marine shallow convective cases.  The GCSS set-up for this case was run with no microphysics and this SCM run is configured to replicate that idealization. 

[ARM GCSS Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_ARM_shallow.csh)

# Unverified Cases 

We have not checked whether the cases below actually run successfully or provide credible output.  We are archiving them here in case others need them before we have time to perform any testing.

## ATEX - Trade Wind Cumuli Under a Strong Inversion

**Overview**: This case is based on the Atlantic Trade Wind Experiment (ATEX) that took place in February 1969 in the Atlantic northeast trade wind region.  The forcing for this case follows that of the LES intercomparison study of [Stevens et al. (2001) ](https://journals.ametsoc.org/doi/abs/10.1175/1520-0469%282001%29058%3C1870%3ASOTWCU%3E2.0.CO%3B2) and represents a case of cumulus under broken stratocumulus.

[ATEX Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_ATEX.csh)

## RACORO - Continental Boundary Layer Clouds 

**Overview**: The routine ARM Aerial Facility (AAF) Clouds with Low Liquid Water Depths (CLOWD) Optical Radiative Observations (RACORO, [Vogelmann et al. (2012)](https://journals.ametsoc.org/doi/pdf/10.1175/BAMS-D-11-00189.1)) field campaign was conducted in Oklahoma between January and July of 2009 with the goal of conducting long-term routine flights in the boundary layer liquid water clouds over the DOE ARM SGP site.  This IOP focuses on a 28 day period in May of 2009, which predominately consisted of cumulus convection in the observations.  The forcing was created from the NOAA Rapid Update Cycle (RUC) analyses that were constrained by the ARM surface observations through a variational analysis approach described in [Xie et al. (2004) ](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2003JD004045).

[RACORO Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_RACORO.csh)

## SPARTICUS - Cirrus 

**Overview**: This case is based on the small particles in cirrus clouds (SPARTICUS) field campaign, which took place at the ARM Climate Research Facility from December 2009 through June 2010.  The IOP forcing for this case begins on April 1, 2010 and is 30 days in duration. The forcing was created from the NOAA Rapid Update Cycle (RUC) analyses that were constrained by the ARM surface observations through a variational analysis approach described in [Xie et al. (2004)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2003JD004045).

[SPARTICUS Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_SPARTICUS.csh)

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

