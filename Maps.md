## Railway tracks

`ogr2ogr -f GeoJSON railway_tracks.geojson locationtracks.gpkg locationtracks -s_srs EPSG:3067 -t_srs EPSG:4326 -dim 2`

`tippecanoe -o railway_tracks.pmtiles -zg -n "Railway Tracks" railway_tracks.geojson`
