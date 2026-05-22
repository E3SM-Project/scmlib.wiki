# Introduction

This page describes the Intensive Observation Period (IOP) Cases that can be run with either:
1) [The E3SM Single Column Model (SCM)](https://github.com/E3SM-Project/scmlib/wiki/E3SM-Single-Column-Model-Home)
2) [The Doubly Periodic configuration of SCREAM (DP-SCREAM) cloud resolving model](https://github.com/E3SM-Project/scmlib/wiki/Doubly-Periodic-SCREAM-Home)

This page gives a description of all the cases in our library, which can be run in either of the above configurations.  For each case below, a brief orientation to the case is given along with a description of why you may want to use it.

To obtain scripts for either the E3SM SCM or DP-SCREAM configurations please access the wiki for that configuration (links above).

# References

If you use either E3SM SCM or DP-SCREAM in publication or presentation, please cite the appropriate reference:

E3SM SCM: [Bogenschutz et al. 2020](https://gmd.copernicus.org/articles/13/4443/2020/gmd-13-4443-2020.html)

DP-SCREAM: [Bogenschutz et al. 2023](http://doi.org/10.1029/2022MS003466)

# Directory of Cases

**Verified Cases:** 

[AEROSOLINDIRECT - Study of Aerosol Indirect Effects in China](#aerosolindirect---study-of-aerosol-indirect-effects-in-china)

[ARM95 - Deep Cumulus Convection](#arm95---deep-cumulus-convection)

[ARM97 - Deep Cumulus Convection](#arm97---deep-cumulus-convection)

[ARM GCSS Shallow Convection - Diurnal Cycle of Continental Shallow Convection](#arm-gcss---diurnal-cycle-of-continental-shallow-convection)

[ARM - SGP Continuous Forcing (2004 - 2015)](#arm---sgp-continuous-forcing-(2004---2015))

[BOMEX - Trade Wind Cumulus](#bomex---trade-wind-cumulus)

[CASS - Continental Shallow Cumulus](#cass---composite-continental-shallow-cumulus)

[CGILS - Low Cloud Feedbacks](#cgils---low-cloud-feedbacks)

[COMBLE - Cold Air Outbreak](#comble---cold-air-outbreak)

[DARWIN - Forcing from tropical western pacific](#darwin---forcing-from-tropical-western-pacific)

[DYCOMS RF01 - Nonprecipitating Marine Stratocumulus](#dycoms-rf01---nonprecipitating-marine-stratocumulus)

[DYCOMS RF02 - Drizzling Subtropical Stratocumulus](#dycoms-rf02---drizzling-subtropical-stratocumulus)

[DYNAMO AMIE - Dynamics of the Madden Julian Oscillation](#dynamo-amie---dynamics-of-the-madden-julian-oscillation)

[DYNAMO North Sounding - Dynamics of the Madden Julian Oscillation](#dynamo-north-sounding---dynamics-of-the-madden-julian-oscillation)

[DYNAMO Revelle - Dynamics of the Madden Julian Oscillation](#dynamo-revelle---dynamics-of-the-madden-julian-oscillation)

[EPCAPE - Marine Coastal Stratocumulus](#epcape---eastern-pacific-cloud-aerosol-precipitation-experiment)

[GATE - Tropical Atlantic Deep Convection](#gate---tropical-atlantic-deep-convection)

[GATEIDEAL - Tropical Atlantic Deep Convection](#gateideal---tropical-atlantic-deep-convection)

[GOAMAZON - Green Ocean Amazon](#goamazon---green-ocean-amazon)

[GOAMAZON - Shallow to Deep Transition - Single Pulse Case](#goamazon---shallow-to-deep-transition---single-pulse-case)

[GOAMAZON - Shallow to Deep Transition - Double Pulse Case](#goamazon---shallow-to-deep-transition---double-pulse-case)

[ISDAC - Indirect and semi-direct aerosol campaign](#isdac---indirect-and-semi-direct-aerosol-campaign)

[LAFE - Clear Convective Boundary Layer](#lafe---clear-convective-boundary-layer)

[LBA - Transition from Shallow to Deep Convection](#lba---transition-from-shallow-to-deep-convection)

[MAGIC - Transition from Stratocumulus to Cumulus](#magic---transition-from-stratocumulus-to-cumulus)

[MC3E - Mid-latitude Continental Convective Clouds Experiment](#mc3e---mid-latitude-continental-convective-clouds-experiment)

[MPACE - Mixed-Phase Arctic Cloud Experiment](#mpace---mixed-phase-arctic-cloud-experiment)

[MPACE-B Mixed-Phase Stratocumulus Intercomparison](#mpace-b---mixed-phase-stratocumulus-intercomparison)

[RACORO - Continental Boundary Layer Clouds](#racoro---continental-boundary-layer-clouds)

[RCE - Radiative Convective Equilibrium](#rce---radiative-convective-equilibrium)

[RICO - Trade-Wind Cumulus](#rico---trade-wind-cumulus)

[TRACER TRacking Aerosol Convection interactions ExpeRiment](#tracer---tracking-aerosol-convection-interactions-experiment)

[TWP-ICE Tropical Pacific Warm Pool Deep Convection](#twp-ice---tropical-pacific-warm-pool-deep-convection)

**Unverified Cases:**

[ARM SGP - Southern Great Plains Site](#arm-sgp---southern-great-plains-site)

[ATEX - Trade Wind Cumuli under a Strong Inversion](#atex---trade-wind-cumuli-under-a-strong-inversion)

[SPARTICUS - Cirrus ](#sparticus---cirrus)

[TOGA-COARE - Tropical Pacific Warm Pool Deep Convection](#toga-coare---tropical-pacific-warm-pool-deep-convection)

**E3SM Replay Mode**

[REPLAY - Replay a column from an E3SM run](#replay---replay-a-column-from-an-e3sm-run)

# Verified Cases

We have checked that the run script and IOP files for the cases below are free of obvious bugs and design flaws when run in E3SM SCM.  Unverified cases do not mean they are necessarily flawed, just that they we have not rigorously tested them. 

## AEROSOLINDIRECT - Study of Aerosol Indirect Effects in China

**Overview**: These forcings are derived from observations taken as part of the [Study of Aerosol Indirect Effects in China](https://www.arm.gov/research/campaigns/amf2008aerosolindirect) (AEROSOLINDIRECT).  The ARM mobile facility was deployed to study the Yangtze delta region in southeast China, the center of the satellite rainfall retrieval anomaly and also the area where the aerosol optical depth distribution in China is maximal.  This is a 29 day case spanning November 2008.  

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_AEROSOLINDIRECT.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_AEROSOLINDIRECT.csh

## ARM95 - Deep Cumulus Convection 

**Overview**: This case is based on the IOP that took place in the Southern Great Plains (SGP) in July 1995, which covered a total of 30 days.  This is a convectively driven case [Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2) with a period that contained a wide range of summertime weather conditions.  The first segment of this case is dominated by local convection and frequent heavy precipitation, while the second segment was generally clear and hot.  The last segment of the case was affected by a large, convective complex with sustained precipitation. Data from this IOP formed the basis for the ARM/GCSS Case 1 SCM intercomparison by [Ghan et al. (2000)](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/1999JD900971). The forcing data was developed using the constrained variational analysis method described in [Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2) and [Zhang et al. (2001)](https://journals.ametsoc.org/doi/full/10.1175/1520-0493%282001%29129%3C0295%3AOAOAID%3E2.0.CO%3B2).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_ARM95.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_AEROSOLINDIRECT.csh

## ARM97 - Deep Cumulus Convection

**Overview**: This IOP occurred at the same SGP site as the ARM95 case in June and July of 1997.  Similar to the ARM95 case, this case also features several distinct periods characterized by a wide range of summertime weather conditions. Data from this IOP formed the basis for the ARM/GCSS case 3 SCM/CRM intercomparison by [Xie et al. (2002)](https://rmets.onlinelibrary.wiley.com/doi/pdf/10.1256/003590002320373229) and [Xu et al. (2002)](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1256/003590002321042117). The forcing data was developed using the constrained variational analysis method described in [Zhang and Lin (1997)](https://journals.ametsoc.org/doi/10.1175/1520-0469%281997%29054%3C1503%3ACVAOSD%3E2.0.CO%3B2) and [Zhang et al. (2001)](https://journals.ametsoc.org/doi/full/10.1175/1520-0493%282001%29129%3C0295%3AOAOAID%3E2.0.CO%3B2).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_ARM97.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_ARM97.csh

## ARM GCSS - Diurnal Cycle of Continental Shallow Convection 

**Overview**: This is a case that simulates the development of shallow cumulus convection over land at the ARM SGP site ([Brown et al. 2002](https://rmets.onlinelibrary.wiley.com/doi/pdf/10.1256/003590002320373210)) from 21 June 1997.  This is a good test case of shallow convection that is an unsteady case and more strong forced, compared to the marine shallow convective cases.  The GCSS set-up for this case was run with no microphysics and this SCM run is configured to replicate that idealization. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_ARM_shallow.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_ARM_shallow.csh

## ARM - SGP Continuous Forcing (2004 - 2015)

**Overview**: This case provides continuous forcing from the [ARM Southern Great Plains (SGP)](https://www.arm.gov/capabilities/observatories/sgp) site from January 2004 through December 2015 ([Xie et al. 2004](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2003JD004045), [Tang et al. 2019](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2018JD029689)).  It is possible to run this case for the entire 11 year period, but users are encouraged to select a desired subset time period to run on (options provided in the script). 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_SGP_continuous.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_SGP_continuous.csh

## BOMEX - Trade Wind Cumulus 

**Overview**: This case is based on the Barbados Oceanographic and Meteorological Experiment (BOMEX) and represents a case of undisturbed trade wind cumulus under steady-state conditions.  The forcing for this case follows that of the LES intercomparison study of [Siebesma et al. (2003)](https://journals.ametsoc.org/doi/full/10.1175/1520-0469%282003%2960%3C1201%3AALESIS%3E2.0.CO%3B2).  The GCSS set-up for this case was run with no microphysics and this SCM run is configured to replicate that idealization. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_BOMEX.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_BOMEX.csh

## CASS - Composite Continental Shallow Cumulus 

**Overview**: The Continental Active Surface-forced Shallow-cumulus (CASS) is a composite case for modeling studies, such as large eddy simulation (LES) and the single-column version of global climate models, developed by [Zhang et al. (2017)](https://journals.ametsoc.org/view/journals/atsc/74/10/jas-d-16-0317.1.xml). CASS represents the typical average behavior of 76 "golden days" of fair-weather shallow cumulus selected from 13 years of summertime observations at the ARM Southern Great Plains (SGP) site. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_CASS.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_CASS.csh

## CGILS - Low Cloud Feedbacks 

**Overview**: This set of cases are designed to study low cloud feedbacks.  They are comprised of three locations (S12 = stratus, S11 = stratocumulus, and S6 = cumulus) and each location has forcing supplied for a control run and a run with sea surface temperatures (SST) + 2K.  Therefore the CGILS subfolder should contain six cases.  The forcing for this case follows that of [Zhang et al. (2012)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2012MS000182).

* E3SM SCM run script name: E3SM_SCM_scripts/CGILS/run_e3sm_scm_CGILS*.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/CGILS/run_dpxx_scream_CGILS*.csh

## COMBLE - Cold Air Outbreak

**Overview**: The Cold-Air Outbreaks in the Marine Boundary Layer Experiment (COMBLE; [Gerts et al. 2023](https://journals.ametsoc.org/view/journals/bams/103/5/BAMS-D-21-0044.1.xml))  conducted by the DOE ARM program, showcases the mixed-phase transition from stratocumulus to cloud rolls and eventually to cellular shallow cumulus convection over the high-latitude Norwegian Sea. This study focuses on a cold-air outbreak (CAO) event observed on 13 March 2020.  Our case specification follows that of the COMBLE-MIP protocol.

* E3SM SCM run script name: E3ffSM_SCM_scripts/run_e3sm_scm_COMBLE.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_COMBLE.csh

## Darwin - Forcing From Tropical Western Pacific

**Overview** This is a series of forcing files from the ARM Tropical Western Pacific (TWP) Ocean site, located in Darwin, Australia.  Note that the forcing for this site is not continuous and broken into 11 segments.  The script provided below is configured to run with the first period of forcings taken from the November 03, 2004 for a five day period.

Should the user want to run a different period it is up to the user to enter the correct starting dates and run time in the scripts.  This can easily be done by using nco commands with the forcing files.  Additional forcing files that are available:

1. DARWIN_0405_p1_iopfile_4scam.nc (**Start date**: November 3, 2004; **Duration**: 5 days)
2. DARWIN_0405_p2_iopfile_4scam.nc (**Start date**: November 11, 2004; **Duration**: 45 days)
3. DARWIN_0405_p3_iopfile_4scam.nc (**Start date**: January 6, 2005; **Duration**: 4 days)
4. DARWIN_0405_p4_iopfile_4scam.nc (**Start date**: January 17, 2005; **Duration**: 6 days)
5. DARWIN_0405_p5_iopfile_4scam.nc (**Start date**: January 27, 2005; **Duration**: 29 days)
6. DARWIN_0405_p6_iopfile_4scam.nc (**Start date**: February 28, 2005; **Duration**: 36 days)
7. DARWIN_0506_p1_iopfile_4scam.nc (**Start date**: November 10, 2004; **Duration**: 156 days)
8. DARWIN_0506_p2_iopfile_4scam.nc (**Start date**: April 18, 2005; **Duration**: 12 days)
9. DARWIN_0607_p1_iopfile_4scam.nc (**Start date**: October 12, 2004; **Duration**: 39 days)
10. DARWIN_0607_p2_iopfile_4scam.nc (**Start date**: November 24, 2004; **Duration**: 42 days)
11. DARWIN_0607_p3_iopfile_4scam.nc (**Start date**: January 8, 2005; **Duration**: 8 days)  

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_DARWIN.csh
* DP-SCREAM run script name: DP_SCREAM_scripts/run_dpxx_scream_DARWIN.csh

## DYCOMS RF01 - Nonprecipitating Marine Stratocumulus 

**Overview**: Research flight 1 of the second Dynamics and Chemistry of Marine Stratocumulus field campaign (hereafter DYCOMS RF01) sampled sampled nonprecipitating marine stratocumlus under a strong inversion.  the forcing for this case follows that of the LES intercomparison study of [Stevens et al. (2005)](https://journals.ametsoc.org/doi/full/10.1175/MWR2930.1). The GCSS set-up for this case was run with no microphysics and this SCM run is configured to replicate that idealization. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_DYCOMSrf01.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_DYCOMSrf01.csh

## DYCOMS RF02 - Drizzling Subtropical Stratocumulus 

**Overview**: Research flight 2 of the second Dynamics and Chemistry of Marine Stratocumulus field campaign (hereafter DYCOMS RF02) sampled drizzling stratocumulus off the coast of California during the night of 11 July 1999.  Data from this flight formed the basis for a SCM intercomparison by [Wyant et al. (2007)](https://agupubs.onlinelibrary.wiley.com/doi/abs/10.1029/2007JD008536) and an LES intercomparison by [Ackerman et al. (2009)](https://journals.ametsoc.org/doi/abs/10.1175/2008MWR2582.1).  This is a classic test case for microphysical processes in stratocumulus, which are a cloud regime that climate models traditionally struggle with and which are critical to the planetary energy budget.  

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_DYCOMSrf02.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_DYCOMSrf02.csh

## DYNAMO AMIE - Dynamics of the Madden Julian Oscillation

**Overview** This is a 90 day case from the [Dynamics of the Madden Julian Oscillation](https://www.esrl.noaa.gov/csd/groups/csd3/measurements/dynamo/) (DYNAMO) field campaign which was an IOP over the Indian Ocean to collect data to study the onset of the MJO.  This particular case includes forcing data collected as part of the [AMIE-Gan](https://www.arm.gov/research/campaigns/amf2011amie-gan) field campaign. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_DYNAMO_amie.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_DYNAMO_amie.csh

## DYNAMO North Sounding - Dynamics of the Madden Julian Oscillation

**Overview** This is a 90 day case from the [Dynamics of the Madden Julian Oscillation](https://www.esrl.noaa.gov/csd/groups/csd3/measurements/dynamo/) (DYNAMO) field campaign which was an IOP over the Indian Ocean to collect data to study the onset of the MJO.  This particular case includes forcing data collected from the north sounding array.  

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_DYNAMO_northsounding.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_DYNAMO_northsounding.csh

## DYNAMO Revelle - Dynamics of the Madden Julian Oscillation

**Overview** This is a 90 day case from the [Dynamics of the Madden Julian Oscillation](https://www.esrl.noaa.gov/csd/groups/csd3/measurements/dynamo/) (DYNAMO) field campaign which was an IOP over the Indian Ocean to collect data to study the onset of the MJO.  This particular case includes forcing data collected aboard the R/V Roger Revelle operated by the Scripps Institution of Oceanography.  

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_DYNAMO_revelle.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_DYNAMO_revelle.csh

## EPCAPE - Eastern Pacific Cloud Aerosol Precipitation Experiment

The Atmospheric Radiation Measurement User Facility [Eastern Pacific Cloud Aerosol Precipitation Experiment (EPCAPE)](https://armgov.svcs.arm.gov/research/campaigns/amf2023epcape) was a year-long field campaign conducted in La Jolla, California from 2023–2024 that focused on understanding how aerosols, marine stratocumulus clouds, and precipitation interact along the coastal northeastern Pacific.  Using extensive ground-based, airborne, and remote-sensing observations near Scripps Pier and Mount Soledad, EPCAPE provided a comprehensive observational dataset for evaluating and improving the representation of coastal marine clouds and aerosol–cloud interactions.  Our library includes three cases, each exceeding two and a half days in duration, that focus on periods of well-developed marine stratocumulus and their diurnal cycle as observed at Scripps Pier.

* E3SM SCM run scripts location: E3SM_SCM_scripts/EPCAPE/run_e3sm_EPCAPE_YYYY_MM_DD.csh
* DP-SCREAM run scripts location: DPxx_SCREAM_scripts/EPCAPE/run_dpxx_scream_EPCAPE_YYYY_MM_DD.csh

Where YYYY_MM_DD will be either: 2023-04-26, 2023-07-02, or 2023-05-15.

## GATE - Tropical Atlantic Deep Convection

**Overview**: This case is based on the Global Atmospheric Research Program's Atlantic Tropical Experiment (GATE, [Houze and Betts 1981](https://agupubs.onlinelibrary.wiley.com/doi/pdf/10.1029/RG019i004p00541)), who's goal was to improve basic understanding of topical convection and its role in the global atmospheric circulation.  This is a 20 day case that begins on 30 August 1974.  

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_GATEIII.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_GATEIII.csh

## GATEIDEAL - Atlantic Deep Convection

This case represents an idealized version of the 20 day traditional GATE case.  This is a 24 hours simulation that uses steady state time averaged large scale forcing from the GATEIII observed period.  Radiation tendencies are prescribed in this case.  Due to the relatively short duration of this case it is ideal for performing high resolution cloud resolving model studies.  This case has been used, and is documented in, [Khairoutdinov et al. (2009)](https://agupubs.onlinelibrary.wiley.com/doi/10.3894/JAMES.2009.1.15), [Xu et al. (1992)](https://journals.ametsoc.org/view/journals/atsc/49/24/1520-0469_1992_049_2402_tmboce_2_0_co_2.xml), and [Fu et al. (1995)](https://journals.ametsoc.org/view/journals/atsc/52/9/1520-0469_1995_052_1310_ioraci_2_0_co_2.xml).
  
* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_scream_GATEIDEAL.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_GATEIDEAL.csh

## GOAMAZON - Green Ocean Amazon

**Overview** This is a 23 month case from the Observations and Modeling of the [Green Ocean Amazon](https://www.arm.gov/research/campaigns/amf2014goamazon) (GOAMAZON) field campaign ([Martin et al. 2017](https://journals.ametsoc.org/doi/pdf/10.1175/BAMS-D-15-00221.1) ,[Tang et al. 2016](https://www.atmos-chem-phys.net/16/14249/2016/)).  Observations and forcing are derived from the ARM Mobile Facility, which was located downwind of the city of Manaus, Brazil near Manacapuru from January 2014 to November 2015.  The site was situated so that it experienced the extremes of (i) a pristine atmosphere when the Manaus pollution plume meandered and (ii) heavy pollution and the interactions of that pollution with the natural environment when the plume regularly intersected the site. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_GOAMAZON.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_GOAMAZON.csh

## GOAMAZON - Shallow to Deep Transition - Single Pulse Case

**Overview** The GoAmazon Single-Pulse case is based on the [ARM GoAmazon field campaign](https://www.arm.gov/research/campaigns/amf2014goamazon) and was developed as a benchmark LES forcing case by [Tian and Zhang (2025)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2024GL113920). It represents a locally generated deep convection event on October 15, 2014, characterized by a single round of strong afternoon precipitation occurring before 1400 local time. This case captures the transition from shallow cumulus to deep convection under a relatively cool and moist environment, with higher boundary-layer and free-tropospheric relative humidity, lower sensible heat flux, and higher surface latent heat flux compared to the GoAmazon Double-Pulse case. The forcing follows the exact specifications in [Tian and Zhang (2025)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2024GL113920), and the case is run for twelve hours with results directly comparable to their SAM LES simulations. Unlike the earlier idealized LBA shallow-to-deep transition case [(Khairoutdinov and Randall, 2006)](https://journals.ametsoc.org/view/journals/atsc/63/12/jas3810.1.xml), the GoAmazon Single-Pulse case is grounded in observational data, making it a more realistic testbed for evaluating cumulus transitions in models.

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_GOAMAZON_singlepulse.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_GOAMAZON_singlepulse.csh

## GOAMAZON - Shallow to Deep Transition - Double Pulse Case

**Overview** The GoAmazon Double-Pulse case was also developed from the [ARM GoAmazon field campaign](https://www.arm.gov/research/campaigns/amf2014goamazon) and is described in detail by [Tian and Zhang (2025)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2024GL113920). It is initialized on August 26, 2015, and simulates a day with two rounds of precipitation extending into the evening. The first round features congestus clouds that contribute substantially to surface rainfall, while the second round is dominated by deep convective hot towers. This case captures the gradual transition from shallow cumulus to congestus and then to deep convection under a relatively warmer and drier environment compared to the single-pulse day, with lower boundary-layer humidity, higher sensible heat flux, and reduced latent heat flux. As with the single-pulse case, the forcing parameters follow [Tian and Zhang (2025)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2024GL113920) exactly, and the case is run for twelve hours, enabling direct comparison to their SAM LES simulations. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_GOAMAZON_doublepulse.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_GOAMAZON_doublepulse.csh

## ISDAC - Indirect and semi-direct aerosol campaign 

**Overview**: The [Indirect and semi-direct aerosol campaign](https://www.arm.gov/research/campaigns/aaf2008isdac) is an intensive cloud and aerosol IOP conducted at ARM's North Slope of Alaska (NSA) locale for three weeks in April 2008.  This is a 29 day case. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_ISDAC.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_ISDAC.csh

## MC3E - Mid-latitude Continental Convective Clouds Experiment 

**Overview**: The [Midlatitude Continental Convective Clouds Experiment](https://pmm.nasa.gov/science/ground-validation/mid-latitude-continental-convective-clouds-experiment-mc3e) took place from April 22 - June 6, 2011, near Lamont, Oklahoma in the region surrounding the Department of Energy (DOE) Atmospheric Radiation Measurement (ARM) Program Southern Great Plains Central Facility ([Xie et al. 2014](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2014JD022011)).  A broad variety of cloud and precipitation types were sampled during the MC3E including cumulus clouds, severe thunderstorms, mesoscale convective systems and widespread regions of stratiform precipitation. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_MC3E.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_MC3E.csh

## LAFE - Clear Convective Boundary Layer

This case is based off of forcing from Land-Atmosphere Feedback Experiment (LAFE) at the ARM Southern Great Plain (SGP) site in August 2017 ([Bauer et al. 2023](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2022JD037212)).  For our case we select forcing from August 23, 2017, as observations indicate clear sky conditions throughout the period. Initialization occurs at 0530 local time, and the simulations run for 15 hours.

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_scream_LAFE.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_LAFE.csh

## LBA - Transition From Shallow to Deep Convection

This six hour case represents an idealized simulaiton of the shallow-to-deep cumulus convection transition.  The simulated case is based on idealization of observations made during the Large-Scale Biosphere-Atmosphere (LBA) experiment in Amazonia, Brazil during the boreal winter of 1999.  This cases follows the setup from that documented in [Khairoutdinov et al. (2006)](https://journals.ametsoc.org/view/journals/atsc/63/12/jas3810.1.xml?tab_body=fulltext-display).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_scream_LBA.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_LBA.csh

## MAGIC - Transition from Stratocumulus to Cumulus 

**Overview**: To study the warm-phase transition from stratocumulus to cumulus in the subtropics we use forcing from the Marine ARM Global Energy and Water Cycle Experiment Cloud System Study/Working Group on Numerical Experimentation (GCSS/WGNE) Pacific Cross-Section Intercomparison (GPCI) Investigation of Clouds (MAGIC) campaign. This case simulates the first part of the 15th trip, known as Leg 15A. Leg 15A occurred from July 20 to July 25, 2012, as the ship traveled from Los Angeles to Honolulu.  This case follows that described in [McGibbon and Bretherton](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2017MS000924) with modifications to the initialization time as described in [Zheng et al. 2020](https://journals.ametsoc.org/view/journals/mwre/148/8/mwrD190349.xml).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_scream_MAGIC.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_MAGIC.csh

## MPACE - Mixed-Phase Arctic Cloud Experiment

**Overview**: [The Mixed-Phase Arctic Cloud Experiment](https://www.arm.gov/research/campaigns/nsa2004arcticcld) (MPACE, [Verlinde et al. 2007](https://journals.ametsoc.org/doi/abs/10.1175/BAMS-88-2-205), [Xie et al. 2006](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2005JD006950)) sampled clouds over open ocean near Barrow, AK with the goal to collect observations to advance the understanding of the dynamics and microphysical processes in mixed-phase clouds.  This case contains forcing for the entire IOP period.

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_MPACE.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_MPACE.csh 

## MPACE-B - Mixed-Phase Stratocumulus Intercomparison 

**Overview**: The Mixed-Phase Arctic Cloud Experiment (MPACE, [Verlinde et al. 2007](https://journals.ametsoc.org/doi/abs/10.1175/BAMS-88-2-205)) sampled clouds over open ocean near Barrow, AK with the goal to collect observations to advance the understanding of the dynamics and microphysical processes in mixed-phase clouds.  Here we use the same forcing of that described in the intercomparison of [Klein et al. (2009)](https://rmets.onlinelibrary.wiley.com/doi/abs/10.1002/qj.416), which represents a cold-air outbreak mixed-phase stratocumulus cloud. 

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_MPACEB.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_MPACEB.csh

## RACORO - Continental Boundary Layer Clouds 

**Overview**: The [routine ARM Aerial Facility (AAF) Clouds with Low Liquid Water Depths (CLOWD) Optical Radiative Observations](https://www.arm.gov/research/campaigns/aaf2009racoro) (RACORO, [Vogelmann et al. (2012)](https://journals.ametsoc.org/doi/pdf/10.1175/BAMS-D-11-00189.1)) field campaign was conducted in Oklahoma between January and July of 2009 with the goal of conducting long-term routine flights in the boundary layer liquid water clouds over the DOE ARM SGP site.  This IOP focuses on a 28 day period in May of 2009, which predominately consisted of cumulus convection in the observations.  The forcing was created from the NOAA Rapid Update Cycle (RUC) analyses that were constrained by the ARM surface observations through a variational analysis approach described in [Xie et al. (2004) ](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2003JD004045).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_RACORO.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_RACORO.csh

## RCE - Radiative Convective Equilibrium

Radiative convective equilibrium (RCE) describes a balance between the cooling of the atmosphere by radiation and the heating through latent heat release and surface fluxes.  RCE has long been used as a simple framework for investigating the behavior of moist convection and studying convective organization ([Held et al. 1993](https://journals.ametsoc.org/view/journals/atsc/50/23/1520-0469_1993_050_3909_rcewet_2_0_co_2.xml)).

* E3SM SCM run script name: Case exclusive to DP-SCREAM
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_RCE.csh

## RICO - Trade-wind cumulus 

**Overview**: Rain in Cumulus over the Ocean (RICO) was a field campaign that took place during November 2004 through January 2005 in the trades over western Africa ([Rauber et al. 2007 ](https://journals.ametsoc.org/doi/abs/10.1175/BAMS-88-12-1912)).  The main goal of the campaign was to measure processes related to the formation of rain in shallow cumulus and how precipitation modifies the structure and ensembles of trade wind clouds.  This case uses the same forcing and setup as that used in the RICO LES intercomparison study of [VanZanten et al. (2011) ](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2011MS000056).  RICO is a good test of maritime shallow convection, but since its forcing is a composite over many days, it is difficult to compare directly against observations.  

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_RICO.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_RICO.csh

## TRACER - TRacking Aerosol Convection interactions ExpeRiment 

**Overview**: The TRACER field campaign focuses on how aerosol properties influence convective cloud life cycles, particularly in the context of Houston's unique urban and industrial emissions from October 2021 to September 2022 (Jensen, 2019). This case is focused on the TRACER Intensive Operational Period (IOP) which took place from June–September 2022. These 4 months were selected to capture peak convective events using the ARM Mobile Facility (AMF1), the second‐generation C‐band Scanning ARM Precipitation Radar, and ancillary instruments such as radiosondes and aerosol measurements (Jensen, 2019).  This case is documented in [Oware et al. (2025)](https://agupubs.onlinelibrary.wiley.com/doi/pdfdirect/10.1029/2025JD044113).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_TRACER.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_TRACER.csh

## TWP-ICE - Tropical Pacific Warm Pool Deep Convection 

**Overview**: This case is based on the [Tropical Pacific Warm Pool International Cloud Experiment](https://www.arm.gov/research/campaigns/twp2006twp-ice) (TWP-ICE), which was an intense airborne measurement campaign conducted in the region near Darwin, Northern Australia in early 2006 with the goal to describe the properties of tropical cirrus and the convection that leads to their formation.  The IOP forcing file for this case begins on 17 January 2006 and is a 27 day case, and described in [Xie et al. (2010)](https://journals.ametsoc.org/doi/10.1175/2009JCLI3071.1).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_TWP06.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_TWP06.csh

# Unverified Cases 

We have not checked whether the cases below actually run successfully or provide credible output.  We are archiving them here in case others need them before we have time to perform any testing.

## ARM SGP - Southern Great Plains Site

**Overview**: This is a series of forcing files from the ARM Southern Great Plains (SGP) site.  This is similar to the ARM Continuous Forcing case, but this contains several periods of forcing that falls outside of that window.  The script provided for this case is set up to run the period that starts on March, 2000 (forcing file SGP0003_iopfile_4scam.nc).  

Note that there are 11 other forcing files available but it is up to the user to enter the correct starting dates and run time in the scripts.  This can easily be done by using nco commands with the forcing files.  Additional forcing files that are available:

1. SGP9704_iopfile_4scam.nc (**Start date**: April 2, 1997; **Duration**: 21 days)
2. SGP9706_iopfile_4scam.nc (**Start date**: June 18, 1997; **Duration**: 29 days)
3. SGP9709_iopfile_4scam.nc (**Start date**: September 15, 1997; **Duration**: 21 days)
4. SGP9804_iopfile_4scam.nc (**Start date**: April 27, 1998; **Duration**: 21 days)
5. SGP9901_iopfile_4scam.nc (**Start date**: January 19, 1999; **Duration**: 21 days)
6. SGP9903_iopfile_4scam.nc (**Start date**: March 1, 1999; **Duration**: 21 days)
7. SGP0003_iopfile_4scam.nc (**Start date**: March 1, 2000; **Duration**: 21 days)
8. SGP0009_iopfile_4scam.nc (**Start date**: September 25, 2000; **Duration**: 13 days)
9. SGP0011_iopfile_4scam.nc (**Start date**: November 27, 2000; **Duration**: 2 days) 
10. SGP0205_iopfile_4scam.nc (**Start date**: May 25, 2002; **Duration**: 21 days)
11. SGP0211_iopfile_4scam.nc (**Start date**: November 6, 2002; **Duration**: 20 days)
12. SGP0305_iopfile_4scam.nc (**Start date**: May 1, 2003; **Duration**: 30 days)

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_SGP.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dp_scream_SGP.csh

## ATEX - Trade Wind Cumuli Under a Strong Inversion

**Overview**: This case is based on the Atlantic Trade Wind Experiment (ATEX) that took place in February 1969 in the Atlantic northeast trade wind region.  The forcing for this case follows that of the LES intercomparison study of [Stevens et al. (2001) ](https://journals.ametsoc.org/doi/abs/10.1175/1520-0469%282001%29058%3C1870%3ASOTWCU%3E2.0.CO%3B2) and represents a case of cumulus under broken stratocumulus.

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_ATEX.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_ATEX.csh

## SPARTICUS - Cirrus 

**Overview**: This case is based on the [Small Particles in Cirrus Clouds](https://www.arm.gov/research/campaigns/aaf2009sparticus) (SPARTICUS) field campaign, which took place at the ARM Climate Research Facility from December 2009 through June 2010.  The IOP forcing for this case begins on April 1, 2010 and is 30 days in duration. The forcing was created from the NOAA Rapid Update Cycle (RUC) analyses that were constrained by the ARM surface observations through a variational analysis approach described in [Xie et al. (2004)](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2003JD004045).

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_SPARTICUS.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_SPARTICUS.csh

## TOGA-COARE - Tropical Pacific Warm Pool Deep Convection 

**Overview**: This case is based on the tropical ocean - global atmosphere (TOGA) coupled ocean atmosphere response experiment (COARE), which was an IOP that took place from 1 November 1992 through 28 February 1993 in the western pacific warm pool to better understand the principle process responsible for coupling of the ocean and atmosphere.  The IOP forcing file for this case begins on 18 December 1992 and is a 22 day case.

* E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_TOGAII.csh
* DP-SCREAM run script name: DPxx_SCREAM_scripts/run_dpxx_scream_TOGAII.csh

# E3SM Replay Mode

## REPLAY - Replay a column from an E3SM run

**Overview** This functionality provides the ability to Replay a column from a full E3SM simulation.  NOTE that currently the E3SM SCM REPLAY option CANNOT provide bit-4-bit reproducibility with an E3SM run.  It can, however, reproduce the behavior of an E3SM column, which is appropriate for most scientific applications. 

***07/10/2024 UPDATE*** The Replay method has been restored in E3SM master (As of April 25, 2024) after quasi-popular demand.  The new documentation is provided below.  

****
REPLAY mode is only compatible with E3SM SCM and NOT DP-SCREAM

Below are the instructions for running on E3SM master.  **Please be sure you are using master AFTER April 25, 2024 commit**.  Note that these changes did not make it in time for the maint-3.0.0 tag.  If you are interested in running replay with the v1 code please see the [Legacy Instructions for Running Replay (in E3SMv1)](https://github.com/E3SM-Project/scmlib/wiki/Legacy-Instructions-for-Running-Replay-(E3SMv1)) and you must use the maint-1.2 branch.  It is not possible to run the v2 code with replay.

Running the E3SM REPLAY option is a multiple phase process:

1. You need to generate the forcing from an E3SM simulation.  To do this, configure your E3SM simulation with the directive "-e3smreplay".  By default, this will generate forcing data at EVERY E3SM time step and for the entire globe and place that data in the *h1* history tape.  This can add up to lots of data very quickly.  Therefore, if there is a particular region of the globe you are interested in, it is strongly advised that you produce forcing for a subset of the globe with the "fincl2lonlat" namelist option.  You can find documentation on this namelist variable in the components/cam/bld/namelist_files/namelist_definition.xml file.

Tip: make sure add "append" when configuring with e3smreplay (i.e. ./xmlchange --id CAM_CONFIG_OPTS --append --val=’-e3smreplay’), else you may overwrite all E3SM default physics packages.

NOTE: It is advisable to NOT add any additional data to fincl2 in your namelist and make sure you are writing at the frequency you want write at.  Set nhtfrq(2) = 1 to output every E3SM timestep (though you don't have to).  Also, it is advised to set mfilt(2) to a large number to ensure all your forcing is in one file (else, they will have to be stitched together manually post-run).

2.  Post-process your output into an IOP file.  For convenience I have added a [script in the repo](https://github.com/E3SM-Project/scmlib/blob/master/E3SM_SCM_scripts/replay_postprocess_global_onecolumn.py).  Please modify the header information.  You will select the lat and lon that you want to replay and this will generate an IOP file for the column closest to that location.

3. Run the E3SM SCM with your forcing file (this will be the *h1* file produced in step 1... or the file produced in step 2 if you had to rename the forcing fields).  You should be using the same E3SM code tag in which you generated the forcing file from.  Please use the E3SM SCM Replay script below and fill out all the required information in the USER DEFINED settings.  After you build the model, you should verify that your namelist settings from your global run and SCM run are as close as possible (compare the atm_in files from the two runs).  If there are significant differences, then change your namelist in your SCM REPLAY script and compile and run again.  

E3SM SCM run script name: E3SM_SCM_scripts/run_e3sm_scm_REPLAY.csh

TIPS: If this is your first time running the REPLAY option it is STRONGLY advised that you test out a short simulation first.  For example, run E3SM for a day or two with your output and make sure this runs in the SCM. 

 



