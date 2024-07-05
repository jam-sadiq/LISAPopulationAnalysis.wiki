LISAPopulationAnalysis wiki!
# Goal
* To reconstruct True distribution using observed events PE samples and probability of detection
# Tasks:
* Check Posterior data with SNR estimation of posteriors with all parameters[intrinsic+extrinsic]
* Choose N(100) random posterior samples for each event  and estimate adaptive KDE (Need to check figure of merit (log likelihood) bw criteria cross validation)
* Estimate pdet on the selected random samaples using same intrinsic parameters but applying Monte Carlo for extrinsic [4 angles/tobs]parameters
* Estimate weighted unadaptive KDE in 2-D and compare with intrinsic distribution[2-D KDE] and oneD histogram
* Get samples from intrinsic data using random  extrinsic params but same intrinsic params [intrinsic- detected distribution]
* Use iterative reweighting on posteriors without pdet or with pdet factor using awKDE and compare with intrinsic-detected distributions/histogram
* Iterative  reweighting on weighted but non adaptive KDE 
* Code that can estimate awKDE with weights (for future)