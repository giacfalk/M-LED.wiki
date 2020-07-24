To estimate household demand in a flexible way, the M-LED framework is designed to ensure a large degree of heterogeneity in residential power demand. 

## Loads generation
We construct 5x2 = 10 archetypical types (five in urban areas, and five in rural settlements) of households by electrical appliance ownership and use patterns.

These are summarised in the `.\ramp` folder under the `Households.xlsx` spreadsheet file. The file reports - for each household class - the appliances owned and 11 parameters that define both the appliance and the user behaviour (ownership, number of appliances per user, appliance power, number of daily functioning windows, windows start and end times, percentage of variability of windows start and end times, daily functioning time, percentual of random variability of daily functioning time, minimum time the appliance is kept on after switch-on event, percentage of occasional use, weekend or weekday use). 

Monthly seasonality is considered for each household class. Therefore a total of 12 months x 10 archetypical types = 120 permutations are considered and can be fully customised. 

These data are an input to the RAMP stochastic load generation model (Lombardi et al. 2019) which is integrated into the M-LED platform. The RAMP model is operated by running the `.\ramp\RAMP_households\Code\RAMP_run.py` script, which reads input files in `.\ramp\RAMP_households\*\Inputs\...` folders where * is Urban/Rural and ... are household tiers. 

**Note that Only a change in those files will affect the results, as the `Households.xlsx` spreadsheet is only a summary of the baseline variants considered in M-LED.**

## Parsing of the demand profiles to households
To allocated the simulated energy demand profiles with each population cluster, the statistical association between the distribution of the population with electricity access across electricity access tiers (based on validated, satellite-derived data on the prevalent tier of electricity access at each pixel from Falchetta et al. 2019) and the type of settlement (urban or rural prevalence), the local population density and the distribution of wealth within of sub-Saharan African countries (based on household survey data from the USAID DHS StatsCompiler).

The `.\residential_r.R` script is responsible for operating the multivariate random forests regression trained on Falchetta et al. 2019 data and to allocate each household without access to electricity enclosed in each cluster to each of the RAMP-generated demand profile archetypes based on inputs processed in the M-LED framework. The latter step is operated in at section #7 of the `.\MLED_hourly.py` main platform code. 




