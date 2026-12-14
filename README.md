# MAPHSA Arches data

Resource models, thesauri, ontologies and data processing scripts for the Arches database of MAPHSA (Mapping the Archaeological Pre-Columbian Heritage of South America). Site records are not included.

## Contents

- `ontology/`: CIDOC CRM 6.2 and its extensions
- `reference_data/`: thesauri, collections and the MAPHSA grid
- `resource_models/`: Heritage Location, Information Resource, Person/Organization and Radiocarbon Date models
- `datasets/vocabularies_new.xlsx`: lookup tables that turn dataset classes into MAPHSA terms
- `extraction/`: nightly export, quality control and enrichment scripts

## Extraction scripts

The scripts need the Arches login in `extraction/credentials.env`. Copy `credentials.env.example` and fill in your own values. The enrichment step also uses spatial datasets that are too large for this repository: SRTM, MapBiomas, ESA WorldCover, GADM, OpenStreetMap waterways, HWSD 2.0, GMSA chronostratigraphic units and the SDG 6 basin map.

## License

[CC BY 4.0](LICENSE). Please credit the MAPHSA project. The ontology files keep their own terms.
