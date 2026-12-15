# MAPHSA Arches data (moved)

This repository is archived. The MAPHSA data model, the daily data quality and enrichment process and their documentation are now in [maphsa_arches](https://github.com/maphsa/maphsa_arches), together with the Arches project code:

- Data model (ontology, thesauri, collections, resource models): [`pkg/`](https://github.com/maphsa/maphsa_arches/tree/main/pkg)
- Daily data quality and enrichment, and its datasets: [`extraction/`](https://github.com/maphsa/maphsa_arches/tree/main/extraction)

The files here are kept for reference, under [CC BY 4.0](LICENSE). The ontology files keep their own terms.

## Version 1 of the data model (deprecated)

[`deprecated/v1/`](deprecated/v1) holds the first version of the MAPHSA data model: ontology, thesauri, collections and resource models. It is no longer used and is kept only as a reference.

**Do not load it into a current MAPHSA database.** Its resource models have the same internal IDs as the current ones, so loading them could overwrite or break the current models. To install MAPHSA, use [maphsa_arches](https://github.com/maphsa/maphsa_arches).

Main differences from the current version (v2):

| | Version 1 | Version 2 |
| --- | --- | --- |
| Ontology | CIDOC CRM 6.2 and extensions | The same files |
| Thesauri | 49 | 36: 20 removed, 7 added and the other 29 revised |
| Heritage Location | v1.3, 56 nodes | 46 nodes |
| Information Resource | v1.1, 13 nodes | 16 nodes |
| Person/Organization | v1.1, 10 nodes | 8 nodes |
| Radiocarbon Date | v1.0, 10 nodes | 11 nodes |

Nodes are the fields and groups of fields in each resource model.
