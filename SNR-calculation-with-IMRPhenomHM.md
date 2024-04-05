I used posterior samples for each events for all parameters, intrinsic (M, q, z, Xi1, Xi2), extrinsic(No MonteCarlo) and use [script](https://github.com/JAMSADIQ/LISAPopulationAnalysis/blob/main/selectioneffects/optimal_SNR_on_posteriors_params_with_IMRPhenomHM.py) to get SNR using lisabeta. The waveform model is IMRPhenomHM

### Important Observations
Using the correct approximant IMRPhenomHM and lisabeta there are some events which have posterior samples with large mass ratio and high redshift and for which SNR values are very small. These are events are following in given 91 events.
* catalog_1_yrs.txt.92.87.h5
* catalog_1_yrs.txt.92.195.h5
* catalog_1_yrs.txt.92.332.h5
* catalog_1_yrs.txt.92.337.h5

The plots foe SNR as function of mass ratio and redshift are [here](https://github.com/JAMSADIQ/LISAPopulationAnalysis/tree/main/selectioneffects/Plots)