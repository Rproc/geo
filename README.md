# geo — Geospatial Data Analysis with GeoPandas and Geopy

Study repository created during the Master's program (PPGIHD / UFRRJ, 2019) to practice geospatial data structures, coordinate reference system (CRS) transformations, geocoding, and thematic mapping in Python using **GeoPandas**, **Geopy**, **Matplotlib**, and **Contextily**.

## Notebooks

| Notebook | Topics covered |
|---|---|
| `Data Structures.ipynb` | Core GeoPandas structures (`GeoSeries`, `GeoDataFrame`), geometry columns, centroids, and basic plotting |
| `Geo Manipulation.ipynb` | Reading local shapefiles (`Uso_do_Solo_2018.shp`), CRS inspection and reprojection (`to_crs`), spatial filtering, and geocoding with `geopy` |
| `Mapping Tools.ipynb` | Choropleth maps (e.g., GDP per capita and population), custom colormaps, and colorbar/legend positioning with `make_axes_locatable` |
| `plotting_basemap_background.ipynb` | Converting geometries to Web Mercator (`EPSG:3857`) and overlaying basemap tiles with `contextily` |

## Spatial data

- `Uso_do_Solo_2018.{shp,dbf,shx,prj,cpg}`: Land-use shapefile projected in **SIRGAS 2000 / UTM zone 23S**, used in `Geo Manipulation.ipynb`.

## Requirements and usage

```bash
pip install -r requirements.txt
jupyter notebook
```

Main libraries: `geopandas`, `fiona`, `geopy`, `matplotlib`, `contextily`, and `jupyter`.

> **Compatibility note:** These notebooks were written for GeoPandas 0.x (2019). In GeoPandas >= 1.0, `geopandas.datasets.get_path(...)` was removed (replaced by the `geodatasets` package), CRS strings should use `'EPSG:3395'` instead of `'+init=epsg:3395'`, and default Stamen map tiles in `contextily` have been migrated to other providers (e.g., `ctx.providers.OpenStreetMap.Mapnik`).