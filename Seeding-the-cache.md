The concept of CTOD is to generate tiles dynamically rather than maintaining a large cache. However, for serving extensive datasets, generating terrain tiles for higher zoom levels can be time-consuming. Additionally, the configuration of a Cloud-Optimized GeoTIFF (COG) can significantly impact performance, including factors such as projection, overviews, file size, and tiling. Enabling caching with CTOD allows the option to pre-seed the cache.

For instance, consider the Dutch AHN4 DTM dataset, comprising over 1000 COG files. By utilizing a virtual raster, we can efficiently serve terrain tiles for the entire country. At higher zoom levels, such as 1 to 14, each terrain tile request intersects with multiple files in the VRT. Behind the scenes, all intersecting COGs must be fetched to generate a single tile with height data, a process that can introduce latency, especially when handling numerous terrain tile requests. To mitigate this, pre-seeding the cache for zoom levels 10 to 14 is beneficial. When requesting tiles, specifying a minZoom of 10 ensures that empty tiles are provided for zoom levels 0 to 9, as terrain data at these levels is unnecessary for the Netherlands.

Seeding the cache can be accomplished using the seed_cache.py script, accessible at ./scripts/seed_cache.py. It can be initiated with the command poetry run seed_cache. This straightforward script launches a CTOD service with the --unsafe option to enable generating so-called "unsafe" tiles. It traverses tiles for the specified zoom levels in Morton order, covering all tiles overlapping with the dataset bounds, and stores the resulting terrain tiles in a designated folder.

## seed_cache options

```sh
options:
  -h, --help            show this help message and exit
  -i input_dataset, --input input_dataset
                        input dataset, can be a cog, vrt or mosaic, make sure the path/url is exactly the same as the one being supplied to the server when
                        requesting tiles.
  -o output_folder, --output output_folder
                        Specify the output folder for the cache.
  -m meshing_method, --meshing-method meshing_method
                        The meshing method to use: grid, delatin, martini. Defaults to grid.
  -z zoom_levels, --zoom-levels zoom_levels
                        The zoom levels to create a cache for. Separate multiple levels with '-'.
  --port port           The port to run the server on. Defaults to 5580.
  -r request_count, --request-count request_count
                        Amount of simultaneous requests send to CTOD. Defaults to 10.
  -p request_parameters, --params request_parameters
                        Pass options to tile requests, e.g. 'resamplingMethod=bilinear&defaultGridSize=20'. Defaults to None.
  --overwrite           Add --overwrite to overwrite existing tiles in the cache. Defaults to False.
  --export-layer-json   Add --export-layer-json followed by the max zoom level to create a layer.json in the root directory.
  --no-gzip             Add --no-gzip to disable gzip compression. Defaults to False. Only use if you are going to statically serve the tiles and don't want to use gzip compression.
```

## Example 

```sh
poetry run seed_cache --port 5001 -m grid -i https://my_cloud_storage.com/rasters/ahn4_05m_dtm_4326.vrt -o ./cache -r 20 -z 10-11-12-13-14
```

`--port` Start internal CTOD on port 5001  
`-m` Use [meshing method](https://github.com/sogelink-research/ctod/wiki/Meshing-methods) grid  
`-i` Create the cache for dataset https://my_cloud_storage.com/rasters/ahn4_05m_dtm_4326.vrt  
`-o` Output tiles to ./cache  
`-r` Use 20 parallel requests  
`-z` Seed the cache for zoom levels 10, 11, 12, 13 and 14  

## Output

Input datasets can encompass various types of paths, necessitating the creation of a unique identifier for folder organization. The hexadecimal string derived from the provided input dataset (-i), encoded to UTF-8, serves as the basis for generating a folder name. Additionally, within this folder structure, another directory is established to accommodate different meshing methods if opting for a cache spanning multiple meshing techniques for the same dataset.

```sh
{output dir}/{hex of utf-8 encoded dataset}/{meshing method}/{z}/{x}/{y}.terrain
```

## Generate tiles for static serving

When you want to use CTOD to generate tiles that you can dump somewehere and serve outside CTOD it is likely that you also want the `tileset.json` and don't want the `.terrain` tiles to be in gzip format. Just add `--export-layer-json` and `--no-gzip` to the seed_cache script.

```sh
poetry run seed_cache --port 5001 -m grid -i https://my_cloud_storage.com/rasters/ahn4_05m_dtm_4326.vrt -o ./cache --export-layer-json --no-gzip -r 20 -z 10-11-12-13-14
```