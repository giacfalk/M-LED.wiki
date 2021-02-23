## Welcome to the M-LED wiki 
These pages provide the official documentation for the M-LED (Multi-sectoral Latent Electricity Demand) platform. Information about the customisation parameters and assumptions for the sectoral electricity demand characterisation is presented here. The platform has been developed and tested in a Windows 10 environment.

## Setting up the environment
1. Clone the MLED repository and extract it in a custom location.

2. Download the MLED_database.zip file from the M-LED Zenodo repository [https://zenodo.org/...] and unzip it to a path on your local machine. **Ensure to unzip the database in a location where there are several gigabytes of space available, otherwise the process will file. This space will not be occupied permanently, but is required for the data processing to succeed.** The folder contains data for replicating the Kenya country study, as well as an 'data_sources.txt' instructions file to support for retrieving data for other countries' data.

3. The M-LED platform is written in the R scientific computing language, but in some processing steps it depends on PyQGIS (Python + QGIS algorithm toolbox). A handy automatic wizard batch file (`.\installdependencies.cmd`) is included in the root of the M-LED repository. The file ensures that the software requirements are met on the local machine, and if they are not, it prompts the user to download and install the required software and libraries.

**NB: These steps are only necessary when setting up the environment for the first time. NB2: The `.\installdependencies.cmd` file MUST be run with administrator priviledges (right click -> run as administrator)**

## Understanding and customising the platform 
* [Parameters](https://github.com/giacfalk/M-LED/wiki/Parameters)
* [Input data](https://github.com/giacfalk/M-LED/wiki/Input-data)
* [Electrification estimation](https://github.com/giacfalk/M-LED/wiki/Electrification-estimation)
* [Population clustering](https://github.com/giacfalk/M-LED/wiki/Population-clustering)
* [Residential demand](https://github.com/giacfalk/M-LED/wiki/Residential-demand)
* [Services (schools and healthcare) demand](https://github.com/giacfalk/M-LED/wiki/Services-(schools-and-healthcare)-demand)
* [Irrigation and water pumping demand](https://github.com/giacfalk/M-LED/wiki/Irrigation-and-water-pumping-demand)
* [Crop processing demand](https://github.com/giacfalk/M-LED/wiki/Crop-processing-demand)
* [Productive and commercial demand](https://github.com/giacfalk/M-LED/wiki/Productive-and-commercial-demand)
* [Nexus economic analysis](https://github.com/giacfalk/M-LED/wiki/Nexus-economic-analysis)

## Operating the platform
1. Open the MLED_hourly.R in RStudio (R 3.5+)

2. Navigate to the path where the cloned repository is located and open the `.\wrapper.py` file.

3. Open the manual_parameters.R file and set the correct file path for where you have extracted the M-LED database input data

4. Run the whole script or its individual modules

## (Potential) links to supply-side electrification and nexus models
Soft-links with electricity access models have been so far tested with the [KTH's OnSSET](http://www.onsset.org/) and [JRC's PVGIS](https://ec.europa.eu/jrc/en/pvgis). 

Forthcoming applications intend to link the MLED platform with the [IIASA's NEST tool](https://github.com/iiasa/NEST). 

