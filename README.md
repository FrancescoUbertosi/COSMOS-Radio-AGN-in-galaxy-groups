# COSMOS-Radio-AGN-in-galaxy-groups
FITS table containing radio AGN fractions as a function of galaxy environment, redshift, stellar mass, and radio luminosity, together with ancillary quantities used in the analysis of the radio AGN - environment connection in the COSMOS Web field presented in Ubertosi et al. (submitted to A&amp;A).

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

`f_SF_err_up`: Upper uncertainty on the star-forming galaxy fraction 


The radio luminosity and stellar mass quantities are expressed in logarithmic units as defined in the paper. The radio AGN and star-forming fractions include completeness corrections.
If you use these data products, please cite:
Ubertosi et al. (2026), Astronomy & Astrophysics, submitted (this will be replaced)
