To estimate services demand in a flexible way, the M-LED framework characterises education and healthcare facilities separately on an appliance ownership and use patter level. 

## Loads generation
We construct archetypical types (five for healthcare facilities and one for the representative school) by electrical appliance ownership and use patterns. These are summarised in the `.\ramp` folder under the `Services.xlsx` spreadsheet file. The file reports - for each facility type - the appliances owned and 11 parameters that define both the appliance and the user behaviour (ownership, number of appliances per user, appliance power, number of daily functioning windows, windows start and end times, percentage of variability of windows start and end times, daily functioning time, percentual of random variability of daily functioning time, minimum time the appliance is kept on after switch-on event, percentage of occasional use, weekend or weekday use). Monthly seasonality is considered for each service. Therefore a total of 12 months x 6 archetypical types = 72 permutations are considered and can be fully customised. 

These data are an input to the RAMP stochastic load generation model (Lombardi et al. 2019) which is integrated into the M-LED platform. The RAMP model is operated by running the `.\ramp\RAMP_services\Code\RAMP_run.py`script, which reads input files in `.\ramp\RAMP_services\*\Inputs\...` folders where * is 1.Health/2.School and ... are facility tiers. 

**Note that only a change in those files will affect the results, as the `Services.xlsx` spreadsheet is only a summary of the baseline variants considered in M-LED.**

## Parsing of the demand profiles to facilities







