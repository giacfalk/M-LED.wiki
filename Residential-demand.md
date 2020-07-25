To estimate household demand in a flexible way, the M-LED framework is designed to ensure a large degree of heterogeneity in residential power demand. 

## Population data
The M-LED framework is designed to take as input data for residential data a raster file (.tif) of the population without electricity access at each pixel. In general, this type of layer can be generated starting from a gridded population layer (e.g. the [High Resolution Settlement Layer](https://data.humdata.org/dataset/highresolutionpopulationdensitymaps) or the [WorldPop layers](https://www.worldpop.org/)) and translating it into a population without electricity access based on the [Falchetta et al. (2019) methodology](https://www.nature.com/articles/s41597-019-0122-6). To support this step the handy `.\noaccesspopulation.py` script has been prepared, which however require the user to obtain a Google Earth Engine account ([here](https://earthengine.google.com/new_signup/)) and configure the local machine in advance using the `.\eengcapability.py` script. Note that the user is also required to [manually upload the population raster of interest to the Google Earth Engine asset folder](https://developers.google.com/earth-engine/asset_manager) and edit the corresponding file path in the `.\noaccesspopulation.py` script before running it. 


## Loads generation
We construct 5x2 = 10 archetypical types (five in urban areas, and five in rural settlements) of households by electrical appliance ownership and use patterns.

These are summarised in the `.\ramp` folder under the `Households.xlsx` spreadsheet file. The file reports - for each household class - the appliances owned and 11 parameters that define both the appliance and the user behaviour (ownership, number of appliances per user, appliance power, number of daily functioning windows, windows start and end times, percentage of variability of windows start and end times, daily functioning time, percentual of random variability of daily functioning time, minimum time the appliance is kept on after switch-on event, percentage of occasional use, weekend or weekday use). 

|     Dimension    |     Description    |     Range    |
|:-:|:-:|:-:|
|     Ownership    |     Category of User that   owns the appliance    |     User Type    |
|     Number of appliances per   user    |     Number of that specific   appliance owned by the user    |     Non-negative [-]    |
|     Appliance power    |     Nominal power of the   specific appliance, allows for a random variability in a defined range for   thermal appliances    |     Non-negative [W]    |
|     Number of daily   functioning windows    |     Number of time “windows”   in which the appliance is used during the day    |     1-3   [-]    |
|     Window start and end   times    |     Hours of start and end of   time windows in which the appliance can be used    |     00:00   – 23:59    |
|     % variability of window   start and end times    |     percentage of allowed   random variation of the length of the usage windows    |     0-100   [%]    |
|     Daily functioning time    |     total amount of time that   the appliance is used during one day    |     0-1440   [min]    |
|     % of random variability   of daily functioning time    |     percentage of allowed   random variation of the total daily time of use    |     0-100   [%]    |
|     minimum time the   appliance is kept on after switch-on event    |     minimum amount of time   the appliance stays on after has been switched on    |     0-1440 [min]    |
|     percentage of occasional   use    |     probability that the   appliance is used on a single day    |     0-100 [%]    |
|     Weekends or weekdays use    |     allows to constrain the usage   of the appliance only in weekdays or in weekends periods    |     we / wd / none    |

Monthly seasonality is considered for each household class. Therefore a total of 12 months x 10 archetypical types = 120 permutations are considered and can be fully customised. 

These data are an input to the RAMP stochastic load generation model (Lombardi et al. 2019) which is integrated into the M-LED platform. The RAMP model is operated by running the `.\ramp\RAMP_households\Code\RAMP_run.py` script, which reads input files in `.\ramp\RAMP_households\*\Inputs\...` folders where * is Urban/Rural and ... are household tiers. 

**Note that Only a change in those files will affect the results, as the `Households.xlsx` spreadsheet is only a summary of the baseline variants considered in M-LED.**

## Parsing of the demand profiles to households
To allocated the simulated energy demand profiles with each population cluster, the statistical association between the distribution of the population with electricity access across electricity access tiers (based on validated, satellite-derived data on the prevalent tier of electricity access at each pixel from Falchetta et al. 2019) and the type of settlement (urban or rural prevalence), the local population density and the distribution of wealth within of sub-Saharan African countries (based on household survey data from the USAID DHS StatsCompiler).

The `.\residential_r.R` script is responsible for operating the multivariate random forests regression trained on Falchetta et al. 2019 data and to allocate each household without access to electricity enclosed in each cluster to each of the RAMP-generated demand profile archetypes based on inputs processed in the M-LED framework. The latter step is operated in at section #7 of the `.\MLED_hourly.py` main platform code. 




