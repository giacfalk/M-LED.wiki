## Irrigation water demand 
We combine cropland information with satellite-derived observations of precipitations and evapotranspiration and information about crop scheduling and watering periods (reported in the  `.\MLED_database\input_folder\crop_processing.csv` file for 15 main crops) to accurately estimate the daily water gap that would be necessary to ensure the optimal yield is achieved in each cluster. 

| Dataset | File / folder |
|:-:|:-:|
|  |  |
|  |  |
|  |  |

The water requirement is estimated as `WR_i^y= ∑_m^12▒(AET_i^m-PR_i^m  η CRSHARE_i)/η_c       `
where:
	WR_i^y is the yearly irrigation water requirement at cluster I;
	AET_i^m is the total monthly actual evapotranspiration in cluster i  calculated from the processed geospatial information on each crop’s harvested area [27], the relative crop factors [28] – which depend both on each specific crop and the agroclimatic zone where it is being cultivated –, and the local potential evapotranspiration [26];
	PR_i^m are the monthly cumulative precipitations;
	CRSHARE_i is the share of cropland area over the total cluster area; 
	η is a roots absorption efficiency parameter, set at 0.6.
The artificial irrigation water requirement is increased by dividing it by an irrigation efficiency parameter η_c. This is crop-specific, as each crop is irrigated with either drip, sprinkler, or surface irrigation, for which efficiencies of 0.85, 0.6, and 0.6, respectively, are assumed. Each crop is allocated to a technology following the FAO guidelines [28], with staple crops allocated to surface irrigation, and sprinkler and drip irrigation to vegetables and sugarcane and fruit trees, respectively. Rainfall is given an absorption efficiency of 0.6. Finally, the yearly water requirement per hectare per crop is embedded into each cluster, a weighted sum between the products of such water requirement and the rainfed harvested area of each crop in that cluster is calculated. This results in monthly and yearly water requirement in m3 within each cluster, which is the requirement necessary to attain the potential yield in currently rainfed cropland.

## Groundwater pumping energy


## Groundwater pumping sustainability constraints


## Surface water pumping energy


## Water pumping load curve

