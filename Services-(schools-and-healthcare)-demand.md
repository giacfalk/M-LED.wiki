To estimate services demand in a flexible way, the M-LED framework characterises education and healthcare facilities separately on an appliance ownership and use patter level. 

## Facilities data
The M-LED framework is designed to take as input data for service facilities point vector data (e.g. shapefiles or georeferenced csv files). In the baseline implementation the following files are considered:

`primaryschools = QgsVectorLayer(health_edu_folder + 'Kenya_Open_Data_Initiative_KODI_Primary_Schools.shp',"","ogr")`
`healthcarefacilities = QgsVectorLayer(processed_folder + 'health_facilities_in_kenya.shp',"","ogr")`

To change social services input files, it is necessary to:

1. Retrieve vector data;
2. Change the input path in the abovementioned data lines;
3. Change the field names accordingly in the facilities classification. 

In particular, the default field names are: `['pupils_1', 'pupils_2', 'pupils_3', 'pupils_4', 'pupils_5'] `for the count of pupils at each facility and `['beds_1', 'beds_2', 'beds_3', 'beds_4', 'beds_5'] `for the count of bed facilities, where numbers identify the tier of belonging of the facility;

## Loads generation
We construct archetypical types (five for healthcare facilities and one for the representative school) by electrical appliance ownership and use patterns. These are summarised in the `.\ramp` folder under the `Services.xlsx` spreadsheet file. The file reports - for each facility type - the appliances owned and 11 parameters that define both the appliance and the user behaviour (ownership, number of appliances per user, appliance power, number of daily functioning windows, windows start and end times, percentage of variability of windows start and end times, daily functioning time, percentual of random variability of daily functioning time, minimum time the appliance is kept on after switch-on event, percentage of occasional use, weekend or weekday use). 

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

Monthly seasonality is considered for each service. Therefore a total of 12 months x 6 archetypical types = 72 permutations are considered and can be fully customised. 

These data are an input to the RAMP stochastic load generation model (Lombardi et al. 2019) which is integrated into the M-LED platform. The RAMP model is operated by running the `.\ramp\RAMP_services\Code\RAMP_run.py`script, which reads input files in `.\ramp\RAMP_services\*\Inputs\...` folders where * is 1.Health/2.School and ... are facility tiers. 

**Note that only a change in those files will affect the results, as the `Services.xlsx` spreadsheet is only a summary of the baseline variants considered in M-LED.**

## Parsing of the demand profiles to facilities
The parsing of demand profiles to facilities cannot be fully standardised in the M-LED framework because of the potential differences among the input data and country facilities classification. Therefore, it is responsibility of the user to elaborate on the lines in section `# 7` of the `.\MLED_hourly-py` file. 

In the baseline implementation of the M-LED framework on the Kenyan country-study, we operate the following classifications:

* Healthcare facilities: 1) Classify in tier based on facility type; 2) Calculate representative per-bed tier-specific load curves; 3) Multiply the per-bed tier-specific load curves by the number of beds of each facility; 4) Assume standard tier-specific bed number among facilities without beds availability data.

* Schools: 1) Classify school facilities based on size (pupils); 2)  Calculate representative per-pupil load curves; 3) Multiply the per-pupil tier-specific load curves by the number of pupils of each facility; 4) Assume standard tier-specific pupil number among facilities without pupil count data.

## Densification of facilities to cope with growing needs
To understand the process of facilities densification to meet certain targets (e.g. hospital beds per 1,000 local inhabitants) refer to the pre-print:
Falchetta, G., Hammad, A.T., Shayegh S. Planning universal accessibility to public healthcare in sub-Saharan Africa by 2030 (currently under review, for details contact giacomo.falchetta@feem.it)