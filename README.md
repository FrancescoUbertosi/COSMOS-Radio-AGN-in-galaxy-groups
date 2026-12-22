# COSMOS-Radio-AGN-in-galaxy-groups
We provide three FITS table containing (1): radio AGN radio luminosity functions divided between sources in the field and in galaxy groups, (2) - (3): radio AGN fractions as a function of galaxy environment, redshift, stellar mass, and radio luminosity, together with ancillary quantities used in the analysis of the radio AGN - environment connection in the COSMOS Web field presented in Ubertosi et al. (accepted for publication in A&amp;A). See https://scixplorer.org/abs/2026arXiv261010719U/abstract 

If you use these data products, please cite:
Ubertosi et al. (2026), Astronomy & Astrophysics, accepted. 

---
The table 'RadioLuminosityFunction_AGN_envinronment_z_Lr_COSMOSWeb.fits' includes the measurements used to investigate the radio luminosity function of radio AGN in the field and in galaxy groups as a function of redshift.

### Columns

The columns included in the FITS table are:

`logL_low`, `logL_high`: lower and upper limits of the 1.4 GHz radio luminosity bin 

`z_low`, `z_high`:  Lower and upper redshift limits of the bin 

`phi_field`: number density of radio AGN in the field per unit volume and luminosity interval in the redshift bin

`phi_field_err_lo`, `phi_field_err_up`: lower and upper uncertainties on the number density of radio AGN in the field per unit volume and luminosity interval in the redshift bin

`phi_group`: number density of radio AGN in galaxy groups per unit volume and luminosity interval in the redshift bin

`phi_group_err_lo`, `phi_group_err_up`: lower and upper uncertainties on the number density of radio AGN in galaxy groups per unit volume and luminosity interval in the redshift bin

`z_med_field`: median redshift of radio AGN in the field in the considered bin

`z_med_group`: median redshift of radio AGN in galaxy groups in the considered bin

`V_field_Mpc3`: Total comoving volume for radio AGN in field in the considered redshift bin (Eq. 2 in the paper)

`V_group_Mpc3`: Total comoving volume for radio AGN in galaxy groups () in the considered redshift bin (Eq. 4 in the paper)

`z_16_group`, `z_84_group`: 16th and 84th percentiles of the redshift distribution of radio AGN in galaxy groups

`z_16_field`, `z_84_field`: 16th and 84th percentiles of the redshift distribution of radio AGN in the field

`logLmedgrp`: Median 1.4 GHz radio luminosity of radio AGN in galaxy groups within the bin 

`logL16grp`, `logL84grp`: 16th and 84th percentiles of the 1.4 GHz radio luminosity distribution of radio AGN in galaxy groups within the bin

`logLmedfld`: Median 1.4 GHz radio luminosity of radio AGN in galaxy groups within the bin 

`logL16fld`, `logL84fld`: 16th and 84th percentiles of the 1.4 GHz radio luminosity distribution of radio AGN in galaxy groups within the bin

`N_sources_field`: Number of radio AGN in the field contributing to the bin

`N_sources_group`: Number of radio AGN in galaxy groups contributing to the bin

The computation of the radio luminosity functions includes radio completeness corrections and, for sources residing in galaxy groups, corrections for completeness and purity of galaxy group within the parent catalog (from Toni et al. 2025).

---
The table 'AGN_fraction_vs_envinronment_mass_z_Lr_SFfrac_COSMOSWeb.fits' includes the measurements used to investigate the dependence of the radio AGN fraction on galaxy environment and host-galaxy properties.

### Columns

The columns included in the FITS table are:

`environment`: environment (galaxy group or field) 

`z_min`, `z_max`:  Lower and upper redshift limits of the bin 

`z_med`: central redshift of the bin 

`logL_min`, `logL_max`: Lower and upper limits of the 1.4 GHz radio luminosity bin (logarithmic scale) 

`logM_min`, `logM_max`: Lower and upper limits of the stellar mass bin (logarithmic scale) 

`logM_med`: Median stellar mass of radio AGN in the bin 

`logM_p16`, `logM_p84`: 16th and 84th percentiles of the radio AGN stellar mass distribution 

`f_agn`: Fraction of galaxies hosting a radio AGN in that stellar mass, radio luminosity, redshift, and environment bin

`f_agn_err_low`: Lower uncertainty on the radio AGN fraction 

`f_agn_err_up`: Upper uncertainty on the radio AGN fraction 

`N_agn_eff`: Effective number of radio AGN contributing to the fraction estimate after completeness corrections 

`N_total`: Effective total number of galaxies contributing to the fraction estimate after completeness corrections 

`Lradio_med`: Median 1.4 GHz radio luminosity of radio AGN in the bin 

`Lradio_p16`, `Lradio_p84`: 16th and 84th percentiles of the 1.4 GHz radio luminosity distribution of radio AGN 

`z_agn_med`: Median redshift of radio AGN in the bin 

`z_agn_16`, `z_agn_84`: 16th and 84th percentiles of the redshift distribution of radio AGN 

`f_SF`: Fraction of star-forming galaxies contributing to the number of radio AGN in the bin

`f_SF_err_low`: Lower uncertainty on the star-forming galaxy fraction 

The radio luminosity and stellar mass quantities are expressed in logarithmic units as defined in the paper. The radio AGN and star-forming fractions include completeness corrections.

---
The table 'AGN_fraction_vs_mass_z_allLr_SFfrac_COSMOSWeb.fits' includes the measurements used to investigate the dependence of the radio AGN fraction on galaxy environment and host-galaxy properties, above a threshold of 10^22 W/Hz in 1.4 GHz radio luminosity.

### Columns

The columns included in the FITS table are:

`environment`: environment (galaxy group or field) 

`z_min`, `z_max`:  Lower and upper redshift limits of the bin 

`z_med`: central redshift of the bin 

`logL_min`, `logL_max`: Lower and upper limits of the 1.4 GHz radio luminosity bin (logarithmic scale) 

`logM_min`, `logM_max`: Lower and upper limits of the stellar mass bin (logarithmic scale) 

`logM_med`: Median stellar mass of radio AGN in the bin 

`logM_p16`, `logM_p84`: 16th and 84th percentiles of the radio AGN stellar mass distribution 

`f_agn`: Fraction of galaxies hosting a radio AGN in that stellar mass, redshift, and environment bin

`f_agn_err_low`: Lower uncertainty on the radio AGN fraction 

`f_agn_err_up`: Upper uncertainty on the radio AGN fraction 

`N_agn_eff`: Effective number of radio AGN contributing to the fraction estimate after completeness corrections 

`N_total`: Effective total number of galaxies contributing to the fraction estimate after completeness corrections 

`Lradio_med`: Median 1.4 GHz radio luminosity of radio AGN in the bin 

`Lradio_p16`, `Lradio_p84`: 16th and 84th percentiles of the 1.4 GHz radio luminosity distribution of radio AGN 

`z_agn_med`: Median redshift of radio AGN in the bin 

`z_agn_16`, `z_agn_84`: 16th and 84th percentiles of the redshift distribution of radio AGN 

`f_SF`: Fraction of star-forming galaxies contributing to the number of radio AGN in the bin

`f_SF_err_low`: Lower uncertainty on the star-forming galaxy fraction 

`f_SF_err_up`: Upper uncertainty on the star-forming galaxy fraction 


The radio luminosity and stellar mass quantities are expressed in logarithmic units as defined in the paper. The radio AGN and star-forming fractions include completeness corrections.
