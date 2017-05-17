# Issues
## Interface
Register an xarray accessor: http://xarray.pydata.org/en/stable/internals.html#extending-xarray
* geo (too generic, possible candidate for aospy or some other package)
* geospatial (too long?
* crs (collision with attrs and data_vars)
* ???

## CRS support
Options are:
### NetCDF-CF
NetCDF is the basis for the structure of `xarray`, but the standard way to store a CRS defined by NetCDF-CF is to use the attrs of an empty data variable.
We could keep this and promote it to a dimensionless coordinate.
### Rasterio
> Rasterio follows pyproj and uses PROJ.4 syntax in dict form as its native CRS syntax. If you want a WKT representation of the CRS, see the CRS class’s wkt attribute.
This seems much more sensible!


## Properties
* `affine` (using affine.Affine from https://github.com/sgillies/affine)
* `extent` (using ogr.Geometry or wkt string?)
* `crs` (using wkt string?)


## Methods
* `reproject(proj, scale)`
* `scale(scale, resampling)` / `resample()`
* `add_labels()` *need better name* adds coordinate
* `mask(shape)` rasterize the shape and apply to the array
* other rasterio style features

## Plotting
* cartopy?

## Dask
* Optionally create chunks on GeoTIFF internal blocks, NetCDF chunks etc?
* dask versions of the above functions, where possible...
 - windowed reproject on `nearest` resampling

## Input
* NetCDF
* OpenDAP
* GeoTIFF
* GDAL/rasterio object
* Adding geospatial information to an existing xarray
* WCS / WCS2.0-EO

## Output
* standard use of `xarray.Dataset.to_netcdf()`
* NetCDF-CF compliant version
* GeoTIFF version
