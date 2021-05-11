
# Global view

- To do: 🔴
- In progress: 🚧
- Done: ✔️

# OGS-v0

## Data Tasks
### OGS-Explore

| Takss | Responsible | Status | Notebooks | Data catalog |
| --- |--- |--- |--- |--- |
| Explore GCP | [Yann](https://github.com/bouffan) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/gcp/GCP_Exploration.ipynb) | [GCP Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/gcp/data-desc.json) |
| Explore CDP| [Florestan](https://github.com/florestan92) | 🚧 | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/cdp/cdp-notebook.ipynb) |  |
| Explore WRI-CAIT| [Clement](https://github.com/CJeannesson) | 🚧 | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/wri-cait-data-exploration.ipynb) |  |
| Explore WRI-UNFCCC| [Lara](https://github.com/lara-krm) | 🚧 | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/wri-unfccc-data-exploration.ipynb) |  |
| Explore OWID | [Line](https://github.com/linetonthat) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/wri-unfccc-data-exploration.ipynb) |  [OWID Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/owid/data-desc.json) |
| Explore PRIMAP-HIST| [Sebastien](https://github.com/sebastienbourgeois) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/primap-hist/primap-hist-exploration.ipynb) |  [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/primap-hist/primap-hist-data-desc.json) |
| Explore OECD | [Ernesto](https://github.com/egregorimar) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/oecd/oecd-data-exploration.ipynb) |  [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/oecd/oecd-data-description.json) |
| Explore CDIAC| [Diem](https://github.com/diem-ai), [Antoine H](https://github.com/ibhalin) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/cdiac/cdiac_analysis_diemb.ipynb) |  [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/cdiac/data-desc.json) |
| Explore EDGAR | [David](https://github.com/djam-dev) | 🚧 |  |   |
| Explore ADEME | [Saif](https://github.com/S-AI-F) | 🚧 | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/ademe/ademe-beges-data-exploration.ipynb) |  [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/ademe/ademe-data-description.json) |

### OGS-Integrate

#### Testing integration model

The goal of this phase consists of testing the integration data model schema and producing for each data source:
- Necessary fields and cotegories mapping based on this document: https://docs.google.com/spreadsheets/d/1CnTpHjZZZepgJ1o1VuQUN61ZaLLRtM1OhZzJU9HCPaY/edit#gid=2038606787
- Notebook for mapping data source with the defiend data model
- A json file containing the mapped data source and stored in a `data source name/mapped/Mappaed_datasourcename.json`

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Staging data model | [Rafael](https://github.com/RafaelCartenet), [Gilles](https://github.com/gillesgit-hub)  | ✔️ | [Staging data model doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Data-model) | 
| Staging data mapping| [Saif](https://github.com/S-AI-F)  | ✔️ | [Staging data mapping doc](https://docs.google.com/spreadsheets/d/1CnTpHjZZZepgJ1o1VuQUN61ZaLLRtM1OhZzJU9HCPaY/edit#gid=2038606787) | 
| GCP - Mapping test | [Yann](https://github.com/bouffan)  | 🚧  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/gcp/Mapping_GCP.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data/ghg-emissions/gcp/mapped/mapped_data_GCP.json) | 
| OWID - Mapping test | [Line](https://github.com/linetonthat)  | 🚧  |  | 
| WRI-CAIT - Mapping test | [Clement](https://github.com/CJeannesson)  | 🚧  |  | 
| WRI-UNFCCC - Mapping test | [Lara](https://github.com/lara-krm)  | 🚧  |  | 
| CDP - Mapping test | [Florestan](https://github.com/florestan92)  | 🚧  |  | 
| PRIMAP-HIST - Mapping test | [Sebastien](https://github.com/sebastienbourgeois) | 🚧  |  | 
| OECD - Mapping test | [Ernesto](https://github.com/egregorimar) | 🚧  |  | 
| EDGAR - Mapping test | [David](https://github.com/djam-dev) | 🚧  |  | 
| CDIAC - Mapping test | [Diem](https://github.com/diem-ai) | 🚧  |  | 
| ADEME - Mapping test | [Saif](https://github.com/S-AI-F) | 🚧  |  | 
| S3 storage structure | [Saif](https://github.com/S-AI-F) | 🚧  | [S3 storage doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Datalake) | 
| S3 copying mapped data | [Saif](https://github.com/S-AI-F) | 🚧  | [S3 storage doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Datalake) | 

#### Data source integration

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Building connector framework | [Rafael](https://github.com/RafaelCartenet) | ✔️ | [Connectors Tutoriall doc](https://github.com/OpenGeoScales/ogs-connectors) |
| GCP - Integration | [Yann](https://github.com/bouffan)  | 🔴  |  | 
| OWID - Integration | [Line](https://github.com/linetonthat)  | 🔴  |  | 
| WRI-CAIT - Integration| [Clement](https://github.com/CJeannesson)  | 🔴  |  | 
| WRI-UNFCCC - Integration | [Lara](https://github.com/lara-krm)  | 🔴 |  | 
| CDP - Integration | [Florestan](https://github.com/florestan92)  | 🔴  |  | 
| PRIMAP-HIST - Integration | [Sebastien](https://github.com/sebastienbourgeois) | 🔴  |  | 
| OECD - Integration | [Ernesto](https://github.com/egregorimar) | 🔴  |  | 
| EDGAR - Integration | [David](https://github.com/djam-dev) | 🔴  |  | 
| CDIAC - Integration | [Diem](https://github.com/diem-ai) | 🔴  |  | 
| ADEME - Integration | [Saif](https://github.com/S-AI-F) | 🔴  |  | 

### OGS-Store

### OGS-Expose

## Cloud infrastructure

## Communication

## Product management

## Administrative

# OGS-v1
