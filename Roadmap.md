
# Global view

This document provides a global view of the OpenGeoScales project features and status with respect to its different dimensions.


<p align="center">
  <img src="https://github.com/OpenGeoScales/Management/blob/main/images/Features.png" />
</p>

Nomenclature: 
- To do: 🔴
- In progress: 🚧
- Done: ✔️

# OGS-v0

## Data Features

<p align="center">
  <img src="https://github.com/OpenGeoScales/Management/blob/main/images/Roadmap and needs (1).png" />
</p>

### Explore

#### Goals

Explore ghg emissions data provided by various data sources and share data analysis notebooks.

#### Tasks

| Tasks | Responsible | Status | Delivery | 
| --- |--- |--- |--- |
| Explore GCP | [Yann](https://github.com/bouffan) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/gcp/GCP_Exploration.ipynb) | 
| Explore CDP| [Florestan](https://github.com/florestan92) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/cdp/cdp-notebook.ipynb) | 
| Explore WRI-CAIT| [Clement](https://github.com/CJeannesson) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/wri-cait-data-exploration.ipynb) |  
| Explore WRI-UNFCCC| [Lara](https://github.com/lara-krm) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/wri-unfccc-data-exploration.ipynb) |  
| Explore OWID | [Line](https://github.com/linetonthat), [Jinqi](https://github.com/JinqiWANG66) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/wri-unfccc-data-exploration.ipynb) | |
| Explore PRIMAP-HIST| [Sebastien](https://github.com/sebastienbourgeois) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/primap-hist/primap-hist-exploration.ipynb) |  
| Explore OECD | [Ernesto](https://github.com/egregorimar) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/oecd/oecd-data-exploration.ipynb) |  
| Explore CDIAC| [Diem](https://github.com/diem-ai), [Antoine H](https://github.com/ibhalin) | ✔️ | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/cdiac/cdiac_analysis_diemb.ipynb) |  
| Explore EDGAR | [David](https://github.com/djam-dev) | 🚧 |  |   |
| Explore ADEME | [Saif](https://github.com/S-AI-F), [Gael](https://github.com/gaelfortin) | 🚧 | [Raw Data Exploration](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/ademe/ademe-beges-data-exploration.ipynb) | 

#### Board

- [Data Exploration Board](https://github.com/OpenGeoScales/ogs-data-exploration/projects/1)


### Catalog

#### Goals

Document data sources by referencing metadata and providing a json file synthesizing data secription (spatial and temporal converage, resolution, completeness...)

#### Tasks

| Takss | Responsible | Status | Delivery |
| --- |--- |--- |--- |
| GCP dataset description | [Yann](https://github.com/bouffan) | 🔴 |   |
| CDP dataset description| [Florestan](https://github.com/florestan92) | 🔴 |   |
| WRI-CAIT dataset description| [Clement](https://github.com/CJeannesson) | ✔️ | [Data Catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/wri/wri-cait-data-desc.json)  |
| WRI-UNFCCC dataset description| [Lara](https://github.com/lara-krm) | 🔴 | |  |
| OWID dataset description | [Line](https://github.com/linetonthat), [Jinqi](https://github.com/JinqiWANG66) | ✔️ |  [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/owid/data-desc.json) |
| PRIMAP-HIST dataset description| [Sebastien](https://github.com/sebastienbourgeois) | ✔️ |   [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/primap-hist/primap-hist-data-desc.json) |
| OECD dataset description | [Ernesto](https://github.com/egregorimar) | ✔️ |   [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/oecd/oecd-data-description.json) |
| CDIAC dataset description| [Diem](https://github.com/diem-ai), [Antoine H](https://github.com/ibhalin) | ✔️ |  [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/cdiac/data-desc.json) |
| EDGAR dataset description | [David](https://github.com/djam-dev) | 🚧 |  |   |
| ADEME dataset description | [Saif](https://github.com/S-AI-F), [Gael](https://github.com/gaelfortin) | 🚧 |  [Data catalog](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data-catalog/ghg-emissions/ademe/ademe-data-description.json) |
| Combine Data catalog | [Line](https://github.com/linetonthat), [Saif](https://github.com/S-AI-F) | 🔴 |   |

#### Board

- [Data Exploration Board](https://github.com/OpenGeoScales/ogs-data-exploration/projects/1)

#### Doc

### Integrate

#### Testing integration model

The goal of this phase consists of testing the integration data model schema and producing for each data source:
- Necessary fields and cotegories mapping based on this document: https://docs.google.com/spreadsheets/d/1CnTpHjZZZepgJ1o1VuQUN61ZaLLRtM1OhZzJU9HCPaY/edit#gid=2038606787
- Notebook for mapping data source with the defiend data model
- A json file containing the mapped data source and stored in a `data source name/mapped/Mappaed_datasourcename.json`

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Staging data model | [Rafael](https://github.com/RafaelCartenet), [Gilles](https://github.com/gillesgit-hub)  | ✔️ | [Staging data model doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Data-model) | 
| Staging data mapping| [Saif](https://github.com/S-AI-F)  | ✔️ | [Staging data mapping doc](https://docs.google.com/spreadsheets/d/1CnTpHjZZZepgJ1o1VuQUN61ZaLLRtM1OhZzJU9HCPaY/edit#gid=2038606787) | 
| S3 storage structure | [Saif](https://github.com/S-AI-F) | ✔️  | [S3 storage doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Datalake-AWS-S3) | 
| S3 copying raw data| [Saif](https://github.com/S-AI-F) | ✔️  | [S3 storage doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Datalake-AWS-S3) | 
| GCP - Mapping test | [Yann](https://github.com/bouffan)  | ✔️  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/gcp/Mapping_GCP.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data/ghg-emissions/gcp/mapped/mapped_data_gcp.json) | 
| OWID - Mapping test | [Line](https://github.com/linetonthat)  | ✔️  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/owid/Mapping_OWID_v2.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data/ghg-emissions/owid/mapped/mapped_data_OWID.json) | 
| WRI-CAIT - Mapping test | [Clement](https://github.com/CJeannesson)  | ✔️  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/mapping_cait.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data/ghg-emissions/wri/mapped/mapped_data_wri-cait.json) | 
| WRI-UNFCCC - Mapping test | [Lara](https://github.com/lara-krm)  | ✔️  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/wri/wri-unfccc-mapping-json.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data/ghg-emissions/wri/mapped/mapped_data_wri-unfccc.json) | 
| PRIMAP-HIST - Mapping test | [Sebastien](https://github.com/sebastienbourgeois) | ✔️  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/primap-hist/mapping_primap-hist.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/tree/main/data/ghg-emissions/primap-hist/mapped) | 
| EDGAR - Mapping test | [David](https://github.com/djam-dev), [Yann](https://github.com/bouffan) | ✔️  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/edgar/Mapping_edgar.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/tree/main/data/ghg-emissions/edgar/mapped) | 
| OECD - Mapping test | [Ernesto](https://github.com/egregorimar) | ✔️  | | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/oecd/mapping-oecd.ipynb), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/data/ghg-emissions/oecd/mapped/mapped_data_oecd.json) | 
| CDP - Mapping test | [Florestan](https://github.com/florestan92)  | 🚧  |  | 
| CDIAC - Mapping test | [Diem](https://github.com/diem-ai) | 🚧  | [Mapping script](https://github.com/OpenGeoScales/ogs-data-exploration/tree/main/notebooks/ghg-emissions/cdiac/mapping), [Mapped data](https://github.com/OpenGeoScales/ogs-data-exploration/blob/main/notebooks/ghg-emissions/cdiac/mapping/landuse.json) | 
| ADEME - Mapping test | [Gael](https://github.com/gaelfortin) | 🔴  |  | 
| Cross-datasource Mapping validation | [Yann](https://github.com/bouffan)  | 🚧  |  | 


#### Integration through connector framework

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Building connector framework | [Rafael](https://github.com/RafaelCartenet) | ✔️ | [Connectors Tutorial doc](https://github.com/OpenGeoScales/ogs-connectors) |
| GCP - Integration | [Rafael](https://github.com/RafaelCartenet) [Yann](https://github.com/bouffan)  | ✔️  | [GCP connector](https://github.com/OpenGeoScales/ogs-connectors/tree/main/src/ogs_connectors/pipelines/gcp) | 
| OWID - Integration | [Rafael](https://github.com/RafaelCartenet) [Line](https://github.com/linetonthat)  | 🔴  |  | 
| WRI-CAIT - Integration| [Rafael](https://github.com/RafaelCartenet) [Clement](https://github.com/CJeannesson)  | 🔴  |  | 
| WRI-UNFCCC - Integration | [Rafael](https://github.com/RafaelCartenet) [Lara](https://github.com/lara-krm)  | ✔️ |  | 
| CDP - Integration | [Rafael](https://github.com/RafaelCartenet) [Florestan](https://github.com/florestan92)  | 🔴  |  | 
| PRIMAP-HIST - Integration | [Rafael](https://github.com/RafaelCartenet) [Sebastien](https://github.com/sebastienbourgeois) | 🔴  |  | 
| OECD - Integration | [Rafael](https://github.com/RafaelCartenet) [Ernesto](https://github.com/egregorimar) | 🔴  |  | 
| EDGAR - Integration | [Rafael](https://github.com/RafaelCartenet) [Yann](https://github.com/bouffan) [David](https://github.com/djam-dev) | 🔴  |  | 
| CDIAC - Integration | [Diem](https://github.com/diem-ai) | 🔴  |  | 
| ADEME - Integration | [Rafael](https://github.com/RafaelCartenet) | 🚧  | [ADEME connector](https://github.com/OpenGeoScales/ogs-connectors/tree/main/src/ogs_connectors/pipelines/gcp) | 

#### Slack channel

- [ogs-data-integration](https://join.slack.com/share/zt-qbphsm84-KevSZA7HK78e1EawTdtW4Q)

#### Board

- [Data Mapping Board](https://github.com/OpenGeoScales/ogs-data-exploration/projects/2)

#### Doc

- [Data model definition](https://github.com/OpenGeoScales/ogs-connectors/wiki/Data-model)
- [Data mapping specification](https://docs.google.com/spreadsheets/d/1CnTpHjZZZepgJ1o1VuQUN61ZaLLRtM1OhZzJU9HCPaY/edit#gid=2038606787)

### Aggregate

#### Goals

#### Tasks

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Storage data model | [Rafael](https://github.com/RafaelCartenet), [Gilles](https://github.com/gillesgit-hub), [Diem](https://github.com/diem-ai), [David](https://github.com/djam-dev)  | 🚧  | [Storage data model doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Data-model) | 
| Database building | [Rafael](https://github.com/RafaelCartenet)  | 🚧  |  | 
| geo_component table validation |  | 🔴  |  | 
| emissions table validation |  | 🔴  |  | 
| sectors table validation |  | 🔴  |  | 
| gas table validation |  | 🔴  |  | 

#### Slack channel

- [ogs-data-engineering](https://join.slack.com/share/zt-q7gdqa9h-6L62afU68igNCZRR1M3qMg)

#### Board

#### Doc

### Expose

#### Goals

#### Tasks

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Exposure data model | [Rafael](https://github.com/RafaelCartenet), [Gilles](https://github.com/gillesgit-hub), [Saif](https://github.com/S-AI-F) | 🚧  | [Exposure data model doc](https://github.com/OpenGeoScales/ogs-connectors/wiki/Data-model) | 
| API filters specification | [Saif](https://github.com/S-AI-F) | 🚧  | [Filters sepcificationl doc](https://github.com/OpenGeoScales/ogs-api/wiki/Filters) | 
| API - country root | [Gilles](https://github.com/gillesgit-hub) | ✔️  | [API repository](https://github.com/OpenGeoScales/ogs-api/tree/feature/CreateBaseApi) | 
| API - city root |  | 🔴 |  | 
| API - grid root |  | 🔴 |  | 

#### Board

- [API OGS Board](https://github.com/OpenGeoScales/ogs-api/projects/1)

#### Doc

- [API doc](https://github.com/OpenGeoScales/ogs-api/wiki)

#### Slack channel

- [ogs-data-engineering](https://join.slack.com/share/zt-q7gdqa9h-6L62afU68igNCZRR1M3qMg)

### Data lifecycle overview

| data source | raw exploration | staging - mapping testing | mapped - integration fwk | aggregated - mongodb storage | exposed - mongodb vue | visualized - Shiny web app |
| --- |--- |--- |--- |--- |--- |--- |
| gcp  |✔️   | ✔️   | ✔️   | ✔️ | ✔️ |✔️|
| ademe |✔️   | ✔️   | ✔️   | 🚧 | 🚧 |🔴|
| wri-cait|✔️   | ✔️   | 🔴   | 🔴 | 🔴 |🔴|
| wri-unfccc |✔️   | ✔️   | ✔️   | ✔️ | ✔️ |✔️|
| owid |✔️   | ✔️   | 🔴   | 🔴 | 🔴 |🔴|
| oecd |✔️   | ✔️   | 🔴   | 🔴 | 🔴 |🔴|
| edgar |✔️   | 🚧   | 🔴   | 🔴 | 🔴 |🔴|
| cdp |✔️   | 🚧   | 🔴   | 🔴 | 🔴 |🔴|
| cdiac |✔️   | 🚧   | 🔴   | 🔴 | 🔴 |🔴|

## Cloud infrastructure

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Access management | [Saif](https://github.com/S-AI-F) | ✔️  | [S3 access management](https://github.com/OpenGeoScales/ogs-connectors/wiki/Datalake-access---IAM) | 
| Billing management| [Gilles](https://github.com/gillesgit-hub), [Saif](https://github.com/S-AI-F) | 🚧  |  | 

## Communication

### Website & design

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Logo creation | [Antoine P](https://github.com/gimk) | ✔️ | [Logo visuals](https://drive.google.com/drive/u/1/folders/1jI-u225KRDu8V8DyJ3MoGhqoK4TYFiCg)|
| Graphical charter | [Antoine P](https://github.com/gimk) | ✔️ | [Graphical template](https://drive.google.com/drive/u/1/folders/1jI-u225KRDu8V8DyJ3MoGhqoK4TYFiCg)|
| Website v0 repository | [Saif](https://github.com/S-AI-F) | ✔️ | [Repos website](https://github.com/OpenGeoScales/website) |
| Website v0 content | [Saif](https://github.com/S-AI-F),  [Antoine B](https://github.com/TonioFr), [Antoine P](https://github.com/gimk) | 🚧 | [website](https://opengeoscales.github.io/website/) |
| Website v1 template | [Antoine P](https://github.com/gimk) | ✔️ | [website templates benchmark](https://docs.google.com/document/d/1HmAr6rqY0sF8f9dciIATlQL_amodzU0anZxYO30_y9Q/edit)|
| Website v1 repository | [Saif](https://github.com/S-AI-F) | 🔴 | |
| Website v1 building | [Saif](https://github.com/S-AI-F), [Antoine P](https://github.com/gimk) | 🔴 | |
| Website v1 content | [Saif](https://github.com/S-AI-F), [Antoine B](https://github.com/TonioFr) | 🚧 | |

### Articles & documentation

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Economic Activities referentials | [Antoine B](https://github.com/tonioFr) | 🚧 | [Economic Activities referentials](https://github.com/OpenGeoScales/ogs-data-exploration/wiki/Economic-Activities-referentials)|
| Emissions estimation concepts | [Antoine B](https://github.com/tonioFr) | 🚧 | [Emissions estimation concepts](https://github.com/OpenGeoScales/ogs-data-exploration/wiki/Emissions-estimation-concepts)|
| Project description article | [Saif](https://github.com/S-AI-F), [Antoine B](https://github.com/tonioFr) | ✔️ | [Synthesis article](https://github.com/OpenGeoScales/ogs-data-exploration/wiki#what-is-opengeoscales-)|

### Networking

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Linked'in page | [Saif](https://github.com/S-AI-F) | ✔️ | [Linked'in page](https://www.linkedin.com/company/opengeoscales/)|
| twitter account| [Antoine B](https://github.com/TonioFr) | ✔️ |[twitter account > follow it!](https://twitter.com/OpenGeoScales) |
| Partners referencing | [Saif](https://github.com/S-AI-F),  [Antoine B](https://github.com/tonioFr)  | 🚧 | [potential partners](https://github.com/OpenGeoScales/Management/tree/main/partnership)|
| Partnerships - Open Knowledge Foundation | [Saif](https://github.com/S-AI-F), | 🚧 | |
| Partnerships - GCP | [Saif](https://github.com/S-AI-F), | 🚧 | |
| Partnerships - WRI | [Saif](https://github.com/S-AI-F), | 🚧 | |
| Partnerships - IGE | [Saif](https://github.com/S-AI-F), | 🚧 | |
| Partnerships - Carbone4 | [Saif](https://github.com/S-AI-F),  [Antoine B](https://github.com/tonioFr)  | 🚧 | |

### Events

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Events referencing | [Saif](https://github.com/S-AI-F) | 🚧 | [Events inventory](https://github.com/OpenGeoScales/Management/tree/main/events)|
| Net Zero Challenge | [Saif](https://github.com/S-AI-F) | ✔️ | |
| Open data Days | [Saif](https://github.com/S-AI-F),  [Antoine B](https://github.com/tonioFr) | ✔️ | |
| Cop26 |  |  | |

## Product management

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Short term Roadmap management | [Saif](https://github.com/S-AI-F) | 🚧 | |
| Long term Roadmap management | [Antoine B](https://github.com/TonioFr) | 🚧 | [long term roadmap](https://github.com/OpenGeoScales/ogs-data-exploration/wiki) |
| Contribution rules |  |  | |
| Issue template |  |  | |
| Use cases definition | [Antoine B](https://github.com/TonioFr), [Line](https://github.com/linetonthat) | 🚧 | [Target users and Uses cases](https://github.com/OpenGeoScales/ogs-data-exploration/wiki/Target-users-and-Uses-cases)|

## Administrative

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Association building | [Saif](https://github.com/S-AI-F), [David](https://github.com/djam-dev), [Sophie](https://github.com/SoSo-V) | ✔️ | [Official declaration](https://www.journal-officiel.gouv.fr/document/associations_b/202100141310)|
| Bank account | [Sophie](https://github.com/SoSo-V) | 🚧 | |
| SIREN number | [Saif](https://github.com/S-AI-F) | ✔️ | [SIREN](https://www.societe.com/societe/opengeoscales-899106181.html)|

## Funding

| Tasks | Responsibles | Status | Delivery |
| --- |--- |--- |--- |
| Funding referencing | [Saif](https://github.com/S-AI-F) | 🚧 | [Funding inventory](https://github.com/OpenGeoScales/Management/tree/main/funding) |
| Net Zero Challenge Price | [Saif](https://github.com/S-AI-F) | ✔️ | |
| European Open Data Days Price | [Saif](https://github.com/S-AI-F), [Antoine B](https://github.com/TonioFr) | 🚧 | |
| AWS credits | [Saif](https://github.com/S-AI-F) | 🔴 | |
| Microsoft Azure credits | [Saif](https://github.com/S-AI-F) | 🔴 | |

# OGS-v1
