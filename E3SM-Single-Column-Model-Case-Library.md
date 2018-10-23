# Background 

The goal of this page is to serve as a reference for running the E3SM SCM, in addition to serving as the library for the SCM cases. For each case below, a brief orientation to the case is given along with a description of why you may want to use it.  Links are then provided to an IOP file containing the input data needed to run the case along with a sample run script which configures, compiles, and runs that case.  For verified cases, output from the simulations we did which convinced us the simulation was performed correctly are also included for use as a sanity check that your implementation is performing as intended. 

**NOTE** that recent E3SM master (post May 11, 2017, commit: 43c24616cf3ce0d44d680ab816f0ad5e37e4ec67) should be used to run the E3SM SCM.  If not using E3SM git hooks, issue a 'git submodule update --init' when you update to the latest hash of master to get the new submodule (FATES). 

# Verified Cases

We have checked that the run script and IOP files for the cases below are free of obvious bugs and design flaws when run in E3SM.

## ARM95 - Deep Cumulus Convection 

**Overview**: This case is based on the IOP that took place in the Southern Great Plains (SGP) in July 1995, which covered a total of 30 days.  This is a convectively driven cas[Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2)e with a period that contained a wide range of summertime weather conditions.  The first segment of this case is dominated by local convection and frequent heavy precipitation, while the second segment was generally clear and hot.  The last segment of the case was affected by a large, convective complex with sustained precipitation. Data from this IOP formed the basis for the ARM/GCSS Case 1 SCM intercomparison by [Ghan et al. (2000)](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/1999JD900971). The forcing data was developed using the constrained variational analysis method described in [Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2) and [Zhang et al. (2001)](https://journals.ametsoc.org/doi/full/10.1175/1520-0493%282001%29129%3C0295%3AOAOAID%3E2.0.CO%3B2).

**Verification Notes:** This case is simulated with the expected behavior, with dry periods and segments of vigorous deep convection.

[Run Script](https://github.com/E3SM-Project/scmlib/blob/master/run_acme_scm_ARM97.csh)
