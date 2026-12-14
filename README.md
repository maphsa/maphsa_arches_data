# MAPHSA Arches data

Resource models, thesauri, ontologies and data processing scripts for the Arches database of MAPHSA (Mapping the Archaeological Pre-Columbian Heritage of South America). Site records are not included.

The Arches project code, and how to install it, are in [maphsa_arches](https://github.com/maphsa/maphsa_arches).

## Contents

- `ontology/`: CIDOC CRM 6.2 and its extensions
- `reference_data/`: thesauri and collections
- `resource_models/`: Heritage Location, Information Resource, Person/Organization and Radiocarbon Date models
- `extraction/`: nightly export, quality control and enrichment scripts
- `extraction/datasets/enrichment_lookup_tables.xlsx`: lookup tables that turn dataset classes into MAPHSA terms
- `extraction/datasets/MAPHSA_Grid.gpkg`: the MAPHSA grid, 532 squares used for the MAPHSA Grid Square field

## Loading into Arches

MAPHSA runs on Arches 7.6.5. After installing [maphsa_arches](https://github.com/maphsa/maphsa_arches) and creating its database, load the files from the Arches project folder in this order, replacing `DATA` with the path to this repository:

1. Ontology: `python manage.py load_ontology -s DATA/ontology`
2. Thesauri, once per file in `reference_data/concepts/`: `python manage.py packages -o import_reference_data -s "DATA/reference_data/concepts/FILE.xml" -ow overwrite -st keep`
3. Collections: `python manage.py packages -o import_reference_data -s DATA/reference_data/collections/collections.xml -ow overwrite -st keep`
4. Resource models: `python manage.py packages -o import_graphs -s DATA/resource_models`

The resource models depend on the thesauri and collections, so keep this order.

## Extraction pipeline

`extraction/data_extraction_control_pipeline.sh` keeps the database checked and enriched. Each run:

1. Exports the four resource models to CSV, using the `.mapping` files in `extraction/export/`.
2. Writes reports of missing fields and of unlinked Information Resource and Radiocarbon Date records (`missing_data_*.csv` and `unlinked_data_*.csv` in `extraction/export/`).
3. Keeps the Heritage Locations edited in the last 24 hours, using the Arches edit history.
4. Enriches them with the spatial datasets below and imports them back into Arches.
5. Fills empty Recorder fields with the person who last edited the record.

### Where and when it runs

The pipeline runs on the Arches server itself, as the user that owns the Arches project. It calls Arches' `manage.py` and reads the Arches database directly, so it cannot run from another computer.

It must run every 24 hours, because each run only picks up the edits made in the previous 24 hours. If a run is skipped, the edits from that day are not enriched. MAPHSA runs it every night with cron. To schedule it, for example every day at 00:30, add this line to the crontab of the user that owns the Arches project:

```
30 0 * * * /home/arches-admin/extraction/data_extraction_control_pipeline.sh
```

Each run appends its output to `extraction/logs/extraction.log`. Enriched files are moved to `extraction/export/files_backup/` and deleted after 180 days.

### Setting it up

1. Copy the `extraction/` folder to the server, to `/home/arches-admin/extraction`.
2. Create the folders the pipeline writes to. Git cannot store empty folders, so they are not in this repository:
   `mkdir -p /home/arches-admin/extraction/logs /home/arches-admin/extraction/export/filtered /home/arches-admin/extraction/export/files_backup`
3. Install the Python dependencies in the Arches environment:
   `source /home/arches-admin/ENV/bin/activate && pip install -r /home/arches-admin/extraction/scripts/requirements.txt`
4. Copy `credentials.env.example` to `credentials.env` and fill in an Arches user and the client ID of an OAuth application registered in Arches.
5. Download the spatial datasets (see below).
6. Make the script executable (`chmod +x data_extraction_control_pipeline.sh`) and add it to cron.

The scripts are written for the MAPHSA server, so adapt these before running them elsewhere:

- Paths: the Arches project is in `/home/arches-admin/maphsa_arches`, its Python environment in `/home/arches-admin/ENV`, the `extraction/` folder in `/home/arches-admin/extraction` and the spatial datasets in `/data/Datasets`.
- Server address: `ARCHES_URL` in the pipeline script.
- Recorders: `fill_recorders_24h.py` and `missing_data_po.py` map MAPHSA's Arches user IDs to their Person/Organization records (`USER_TO_PERSON`). Replace them with your own users.

## Spatial datasets

Step 4 fills these Heritage Location fields from each site's coordinates. The datasets are too large to include here. Download them from their providers, prepare them as described in the notes below, and save them in `/data/Datasets` with these file names. Copy `enrichment_lookup_tables.xlsx` and `MAPHSA_Grid.gpkg` from `extraction/datasets/` in this repository into the same folder, because the script reads them from there too.

| Fields filled | Dataset | File |
| --- | --- | --- |
| Land Cover | [MapBiomas](https://brasil.mapbiomas.org/iniciativas-e-produtos/) national initiatives: Argentina, Bolivia, Brazil, Chile, Colombia, Ecuador, Peru, Uruguay and Venezuela 2024; Paraguay 2023 | `MapBiomas_<Country>_<Year>.tif` |
| Land Cover | [ESA WorldCover 10 m 2021 v200](https://zenodo.org/records/7254221): Guyana, Suriname and French Guiana | `ESA_WorldCover_<Country>_2021.tif` |
| Elevation | NASA SRTM GL1 v003 (`SRTMGL1_003`), from [NASA Earthdata Search](https://search.earthdata.nasa.gov/), resampled from 1 to 3 arc-seconds (about 90 m) | `SRTMGL1_003_South_America.tif` |
| Country Name, Administrative Division Name and Type | [GADM](https://gadm.org/formats.html), 13 South American countries | `GADM_South_America.gpkg` |
| Soil Classification | [Harmonized World Soil Database v2.0](https://doi.org/10.4060/cc3823en) (FAO and IIASA; [current HWSD page](https://www.fao.org/land-water/resources/tools/databases/hwsd/en)) | `HWSD2_South_America.gpkg` |
| Bedrock Geology | [Geological Map of South America 2019](https://www2.sgc.gov.co/MGC/Paginas/gmsa5M2019.aspx) (CGMW, [DOI](https://doi.org/10.32685/10.143.2019.929)), chronostratigraphic units | `GMSA_Chronostratigraphic_Units.gpkg` |
| Waterway Name and Type | [OpenStreetMap](https://www.openstreetmap.org) waterways from the [Geofabrik South America extract](https://download.geofabrik.de/south-america.html), edited (see below) | `OSM_Hydrology_South_America_Waterways.gpkg` |
| Drainage Basin Name, Drainage Sub-basin Name | [SDG 6 Basin Map](https://www.fao.org/agroinformatics/training-and-resources/data-sets/data-set-detail/hydrological-basins-new-release/en) (FAO, 2025): 25 major basins and 1,361 sub-basins | `SDG6_Basin_Map_South_America.gpkg` |
| MAPHSA Grid Square | MAPHSA's own grid, included in this repository | `MAPHSA_Grid.gpkg` |

Notes:

- Land Cover combines both sources so that every South American country is covered. MapBiomas does not cover the Guianas, so ESA WorldCover is used there. Paraguay uses 2023 because MapBiomas Paraguay has no 2024 map yet, and 2021 is the latest ESA WorldCover map. Raster classes are converted to MAPHSA terms with the `MapBiomas` and `ESA-Guianas` sheets of `enrichment_lookup_tables.xlsx`.
- Soils use HWSD v2.0 as downloaded from the FAO Soils Portal before version 2.2 replaced it. WRB codes are converted to names with the `HWSD` sheet of `enrichment_lookup_tables.xlsx`. Version 2.2 revises the classifications, so check that sheet before switching.
- The waterways layer keeps only named OpenStreetMap lines tagged as river, stream or tidal channel (388,027 features). Each site gets the nearest one. OpenStreetMap data is © OpenStreetMap contributors, under the ODbL.

How each file was prepared:

- MapBiomas: one map per country, as downloaded, with no clipping or merging.
- ESA WorldCover: one map per country, cut to that country's area.
- SRTM: 1 arc-second tiles merged into one rectangle (110° W to 28° W, 56° S to 21° N) and resampled to 3 arc-seconds.
- GADM: only the 13 South American countries are kept. Boundaries are unchanged.
- HWSD: cut to the rectangle that contains the GADM file, so it also covers Central America, the Caribbean and the Falklands.
- GMSA: as downloaded. The map already covers only South America.
- OpenStreetMap: the Geofabrik South America extract (which includes the Falklands), filtered as described above.
- SDG 6 Basin Map: the South American basins, which reach into Panama and include the Falklands.

None of the layers was cut with the GADM country outlines. All sites are in South America, so the extra areas don't affect the results.

## License

[CC BY 4.0](LICENSE). Please credit the MAPHSA project. The ontology files and the datasets above keep their own terms.
