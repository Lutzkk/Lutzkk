## Lutz Kleemann

M.Sc. student in the [EAGLE Program](https://eagle-science.org/) (Applied Earth Observation and Geoanalysis, JMU Würzburg/DLR) with a focus on hydrology and high-performance computing for **multispectral satellite data**. 

**M.Sc. Thesis (in progress)**: *Upscaling satellite-based snow melt-out dates in the Eastern Alps: a reproducible, uncertainty-aware HPC pipeline (not the final title)*

The pipeline estimates snow melt-out at 30 m resolution across the Austrian and German Alps (hydrological years 2018-2025) from fused Sentinel-2 and Landsat 8/9 imagery. It uses meteorological data to reduce melt-out uncertainty within observation gaps and validates the results against snow stations from multiple providers. The pipeline is built to be transferrable to any area covered by Landsat and Sentinel-2. Other sensors carrying a SWIR band can be implemented.


### Tools

- **Languages:** Python, R, JavaScript
- **Geospatial:** rasterio, geopandas, xarray + xee, odc-stac, GDAL, Google Earth Engine
- **Remote Sensing Data:** Sentinel-1, Sentinel-2, Landsat, EnMAP, UAV multispectral & thermal imagery
- **Machine Learning:** Scikit-learn
- **HPC & DevOps:** Linux/Bash, SLURM, Dask, [Terrabyte](https://www.dlr.de/en/eoc/research-transfer/projects-missions/terrabyte), Git, uv, conda

### Projects

| Project                                                                    | Description                                                                                                                                                                                 |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [**snowsense**](https://github.com/Lutzkk/snowsense)                       | [R package](https://lutzkk.github.io/snowsense/articles/snowsense-example.html) for snow detection and fractional snow cover estimation from satellite imagery                              |
| [**fsc-uas-to-sentinel2**](https://github.com/Lutzkk/fsc-uas-to-sentinel2) | Research Project: Fractional snow cover mapping on the Zugspitzplateau using 2.5 cm drone imagery as reference data for training Support Vector + Random Forest regressors at 10 m resolution | 
