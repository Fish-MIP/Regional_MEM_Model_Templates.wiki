# Welcome to the ISIMIP3a Workflow for Regional Ecosystem Models wiki!

We will update this site with information about the FishMIP3a Workflow for Regional Ecosystem Models described [here](https://github.com/Fish-MIP/FishMIP2.0_ISIMIP3a).

## Implementation workflow
To facilitate the implementation of the FishMIP3a workflow, the [FishMIP Regional Climate Forcing Data Explorer](https://rstudio.global-ecosystem-model.cloud.edu.au/shiny/FishMIP_Input_Explorer/) was developed. Our implementation workflow consists of [nine steps](https://github.com/Fish-MIP/FishMIP_regions/blob/main/outputs/FishMIP_regional_model_workflow.png). Steps 3 and 5 are considered the most challenging steps of the workflow and a number of specific guidelines and sub-steps have been developed to ensure the standardised application of our protocol. More information on these sub-steps can be found [here](https://drive.google.com/file/d/1-Mf3Z7cDgTOcOV14Y90wzDjhKCn8VqMc/view?usp=drive_link).

### Accessing climate data from the Shiny app (step 3 of workflow)

1. Go to the [FishMIP Data Explorer](https://rstudio.global-ecosystem-model.cloud.edu.au/shiny/FishMIP_Input_Explorer/).

2. Under the ‘GFDL model outputs’ tab, select your regional model, the environmental variable of interest (e.g., Sea water Potential Temperature) and any depth bin. Please note the shiny app offers data for the entire water column as a download. You will download a `.zip` folder containing a `zarr` file with temperature data from 1961-2010 for your model area. Please check the ‘About’ tab on the Shiny app for more info on `zarr` files. 

3. Under the ‘Model outputs against observations’ tab, select your regional model, the environmental variable (Sea water Potential Temperature) and any depth bin. You will download a `.zip` folder containing a monthly climatology from i) GFDL and ii) World Ocean Atlas from 1981-2010 for the entire water column, iii) the depth and iv) the area of each grid point within your model area. 

4. If your model is non-spatial, use this [example script](https://github.com/kortegac/Bias_corrected_timeseries/blob/main/scripts/Baltic_Sea_biascorrection_temperature.Rmd) to process the data downloaded from the shiny app. The example provided is for the Baltic Sea Mizer model using seawater temperature at 2.5 m depth, but it can be adapted to any region and any depth.

5. If your model is spatial and depth-resolved, use this [example script](https://github.com/kortegac/Bias_corrected_timeseries/blob/main/scripts/southernBenguela_biascorrection_temperature_polygons.Rmd) to process the data downloaded from the shiny app. The example provided is for the southern Benguela Atlantis model, in which the model area is divided into 18 model polygons and has from one to four depth layers.

### Accessing fishing data from the Shiny app (step 5 of workflow)

1. Go to the [FishMIP Data Explorer](https://rstudio.global-ecosystem-model.cloud.edu.au/shiny/FishMIP_Input_Explorer/).

2. Under the ‘Fishing effort and catch data’ tab, select your regional model and the dataset to visualise (Fishing Effort/Fishing Catch) and download. Based on your selection, you will download a `.zip` folder containing: i) fishing effort/catch data for your model region, ii) dictionary to interpret names of fishing effort/catch data (based on the IMAS data portal), iii) Sea Around Us Project country codes file to translate country code to country names. 
   
3. If you need more information about the gear and functional group codes in the effort and catch dataset, please check this [link](https://data.imas.utas.edu.au/attachments/5c4590d3-a45a-4d37-bf8b-ecd145cb356d/Codes.xlsx). If you have any questions, please let us know.

4. An example script to process fishing effort data can be found [here](https://github.com/Fish-MIP/Fishing_effort-regional_workflow/blob/main/get_prep_fishing.qmd). The example provided is for the Baltic Sea Mizer model, but it can be adapted to any region.


## Tasks and timelines

We asked modellers to complete the following tasks by the end of February 2025:

1. Complete Regional model templates. To do this, you need to submit an [issue](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/issues). Make sure to select the [Regional Ecosystem Model documentation](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/issues/new?template=regional-ecosystem-model-documentation.md) issue option because it will ask specific information about your model.

2. Determine if bias correction is needed for your model. Check the shiny app, under the ‘Model outputs against observations’ tab, you can visualise the data and determine if you need to perform bias correction. If yes, follow the guidelines in the [step 3 of the workflow](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/wiki#accessing-climate-data-from-the-shiny-app-step-3-of-workflow) to develop bias corrected time series to use as forcings on your model.

3. Map the fleets and functional groups from the global effort and catch data (see [step 5 of the workflow](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/wiki#accessing-fishing-data-from-the-shiny-app-step-5-of-workflow)) to the fleets and functional groups in your model. Follow the guidelines [here](https://agupubs.onlinelibrary.wiley.com/action/downloadSupplement?doi=10.1029%2F2024EF004826&file=2024EF004826-sup-0001-Supporting+Information+SI-S01.pdf) to determine if the global effort is suitable for your model area.

## Regional modellers online meetings

We have scheduled monthly meetings to work together to implement the 3a protocol for regional models. Click on the dates below to access notes about our regional modellers meetings.  

* [Meeting December 2024](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/wiki/Regional-Modellers-Meeting-Notes#meeting-december-2024)
* [Meeting January 2025](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/wiki/Regional-Modellers-Meeting-Notes#meeting-january-2025)
* [Meeting February 2025](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/wiki/Regional-Modellers-Meeting-Notes#meeting-february-2025)
* [Meeting March 2025](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/wiki/Regional-Modellers-Meeting-Notes#meeting-march-2025)
* [Meeting April 2025](https://github.com/Fish-MIP/Regional_MEM_Model_Templates/wiki/Regional-Modellers-Meeting-Notes#meeting-may-2025)