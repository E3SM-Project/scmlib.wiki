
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

## MPACE-B Mixed-Phase Stratocumulus 

**Overview**: The Mixed-Phase Arctic Cloud Experiment (MPACE, [Verlinde et al. 2007](https://journals.ametsoc.org/doi/abs/10.1175/BAMS-88-2-205)) sampled clouds over open ocean near Barrow, AK with the goal to collect observations to advance the understanding of the dynamics and microphysical processes in mixed-phase clouds.  Here we use the same forcing of that described in the intercomparison of [Klein et al. (2009)](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1002/qj.416), which represents a cold-air outbreak mixed-phase stratocumulus cloud. 

**Verification Notes**: The model simulates solid cloud cover for the duration of the run, with contributions from both cloud liquid and cloud ice

[MPACE-B Run Script ](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_MPACEB.csh)


