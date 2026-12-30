cookbook-druid-indexer CHANGELOG
===============

## 2.4.4

  - Miguel Negrón
    - [90075d5] Merge pull request #39 from redBorder/improvement/#28026_cookbook_sbom_deps
  - manegron
    - [b19fbf1] Add the cookbook dependencies and the installed packages to the SBOM

## 2.4.3

  - Miguel Negrón
    - [2c61b92] Merge pull request #38 from redBorder/improvement/#28023_actions_node24
  - manegron
    - [b29aa14] Update the pinned actions to their Node 24 versions

## 2.4.2

  - Miguel Negrón
    - [d82e62e] Merge pull request #34 from redBorder/improvement/#27985_pin_ci_tools
  - manegron
    - [21b679c] Pin the CI tools and restrict the workflow token

## 2.4.1

  - Miguel Negrón
    - [d363599] Merge pull request #33 from redBorder/feature/sbom
  - manegron
    - [d363599] Generate the SBOM and the vulnerability report of each release

## 2.4.0

  - Miguel Negrón
    - [55a9590] Merge pull request #32 from redBorder/feature/malware_original_src
  - manegron
    - [cfaba47] Keep the original client of the mails in rb_malware

## 2.3.0

  - Miguel Negrón
    - [9d18c69] Merge pull request #31 from redBorder/feature/cep_detection_window
  - manegron
    - [7c500a9] Keep the window of the events of the correlation detections

## 2.2.0

  - Miguel Negrón
    - [bec0e2c] Merge pull request #30 from redBorder/feature/rb_cep_datasource
  - manegron
    - [ff8d828] Add the rb_cep datasource of the redborder-cep detections

## 2.1.0

  - Miguel Negrón
    - [052ffed] Merge pull request #29 from redBorder/feature/threat_intelligence_detections

## 2.0.0

  - Miguel Negrón
    - [ab59dbf] Merge pull request #28 from redBorder/improvement/#27292_remove_consul
  - manegron
    - [ab59dbf] Merge pull request #28 from redBorder/improvement/#27292_remove_consul
    - [9b6692b] Remove consul dependencies

## 1.2.0

  - Miguel Negrón
    - [fdb4eac] Merge pull request #27 from redBorder/improvement/#27281_redborder_nmsp_mobility_pipeline
  - manegron
    - [fdb4eac] Merge pull request #27 from redBorder/improvement/#27281_redborder_nmsp_mobility_pipeline
    - [0ed4307] Merge branch 'development' into improvement/#27281_redborder_nmsp_mobility_pipeline
    - [61f4fb3] add missing metrics
  - David Vanhoucke
    - [8d9951e] add mobility dimensions and metrics

## 1.1.0

  - nilsver
    - [6b184e6] remove duplicate fields
    - [0fa3d9d] Add more rb-flow-agent dimensions to rb_flow
    - [163d78e] Add rb-flow-agent dimensions to rb_flow

## 1.0.1

  - manegron
    - [3ab9418] Upload cookbook only if opscode-erchef is active

## 1.0.0

  - José Jiménez
    - [a6d623b] add rb_trap

## 0.6.0

  - manegron
    - [f3540cd] Adding user and group to logdir

## 0.5.1

  - manegron
    - [f20c43c] Add missing dimensions in wireless datasource

## 0.5.0

  - manegron
    - [7e9fcca] Add device dimensions to vault, flow and monitor

## 0.4.0

  - Pablo Pérez
    - [c03e277] Add incident fields
    - [821952e] Add incident_uuid

## 0.3.0

  - Pablo Torres
    - [f1b1f51] Feature #22342: Change dimensions
    - [6dea6d0] Feature #22342: Add malware datasource

## 0.2.2
  - Juan Soto
    - [30c2002] Refactor dimensions formatting in rb_host_discovery configuration
    - [865eb69] Add rb_host_discovery configuration with dimensions and metrics

## 0.2.1

  - jnavarrorb
    - [0c87b9e] Remove executable permissions on non-executable files

## 0.2.0

  - Rafael Gomez
    - [301a035] Remove duplicated fields (source and target)
  - Juan Soto
    - [852c617] Refactor dimensions inclusion in action :add to standardize variable names

## 0.1.0

  - Pablo Torres
    - [81069d7] Improvement #21846: move dimensions to yml

## 0.0.3

  - Rafael Gomez
    - [26f8dc3] Remove unused dimensions loading from config action
    - [102bfe1] Remove unused attributes from config resource

## 0.0.2

  - nilsver
    - [4f07e7c] remove flush cache
