# MAPHSA Arches data

Resource models, thesauri, ontologies and data processing scripts for the Arches database of MAPHSA (Mapping the Archaeological Pre-Columbian Heritage of South America). Site records are not included.

## Contents

- `ontology/`: CIDOC CRM 6.2 and its extensions
- `reference_data/`: thesauri, collections and the MAPHSA grid
- `resource_models/`: Heritage Location, Information Resource, Person/Organization and Radiocarbon Date models
- `extraction/`: nightly export, quality control and enrichment scripts
- `extraction/datasets/vocabularies_new.xlsx`: lookup tables that turn dataset classes into MAPHSA terms

## Extraction pipeline

`extraction/data_extraction_control_pipeline.sh` runs every night on the MAPHSA server. It:

1. Exports the four resource models to CSV.
2. Reports missing fields and unlinked Information Resource and Radiocarbon Date records.
3. Keeps the Heritage Locations edited in the last 24 hours.
4. Enriches them with the spatial datasets below and imports them back into Arches.
5. Fills empty Recorder fields with the person who last edited the record.

The scripts need the Arches login in `extraction/credentials.env`. Copy `credentials.env.example` and fill in your own values. Python dependencies are in `extraction/scripts/requirements.txt`.

## Spatial datasets

Step 4 fills these Heritage Location fields from the point's coordinates. The datasets are not included here because of their size; download them from their providers into `/data/Datasets` and keep the file names.

| Fields filled | Dataset | File |
| --- | --- | --- |
| Land Cover | [MapBiomas](https://mapbiomas.org/en): Argentina, Bolivia, Brazil, Chile, Colombia, Ecuador, Peru, Uruguay and Venezuela 2024; Paraguay 2023 | `MapBiomas_<Country>_<Year>.tif` |
| Land Cover | [ESA WorldCover 10 m 2021 v200](https://doi.org/10.5281/zenodo.7254221): Guyana, Suriname and French Guiana | `ESA_WorldCover_<Country>_2021.tif` |
| Elevation | [NASA SRTM GL1 v003](https://doi.org/10.5067/MEaSUREs/SRTM/SRTMGL1.003) (30 m) | `SRTMGL1_003_South_America.tif` |
| Country Name, Administrative Division Name and Type | [GADM](https://gadm.org) | `GADM_South_America.gpkg` |
| Soil Classification | [Harmonized World Soil Database v2](https://doi.org/10.4060/cc3823en) | `HWSD2_South_America.gpkg` |
| Bedrock Geology | [Geological Map of South America 2019](https://doi.org/10.32685/10.143.2019.929) (CGMW), chronostratigraphic units | `GMSA_Chronostratigraphic_Units.gpkg` |
| Waterway Name and Type (nearest river, stream or tidal channel) | [OpenStreetMap](https://www.openstreetmap.org) waterways | `OSM_Hydrology_South_America_Waterways.gpkg` |
| Drainage Basin Name, Drainage Sub-basin Name | [SDG 6 Basin Map](https://www.fao.org/agroinformatics/training-and-resources/data-sets/data-set-detail/hydrological-basins-new-release/en) | `SDG6_Basin_Map_South_America.gpkg` |
| MAPHSA Grid Square | MAPHSA grid, in `reference_data/grid/` | `MAPHSA_Grid.gpkg` |

Land Cover combines both sources so that every South American country is covered. MapBiomas does not cover the Guianas, so ESA WorldCover is used there. Paraguay uses 2023 because MapBiomas Paraguay has no 2024 map yet, and 2021 is the latest ESA WorldCover map. The raster classes are converted to MAPHSA terms with the `MapBiomas` and `ESA-Guianas` sheets of `vocabularies_new.xlsx`, and soil codes with its `HWSD` sheet.

## License

[CC BY 4.0](LICENSE). Please credit the MAPHSA project. The ontology files and the datasets above keep their own terms.
