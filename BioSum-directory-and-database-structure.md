BioSum maintains data in the following six directories (the frcs directory is no longer used):
* db
  * master.mdb contains data imported from FIADB
    * cond, plot, and tree
    * tree_species_groups
    * tree_diameter_groups (user-specified classes)
    * tree_regional_biomass
  * ref_master.mdb
    * tree_species (crosswalks FIA to FVS species by variant)
  * fvsmaster.mdb
    * rx...(user-specified prescriptions and rxpackages)
    * fvs_output_prepost_seqnum... (pre-post sequence numbers for each cycle)
  * project.gdb\datasource (lists names and locations of project tables)
* gis
  * db/gis_travel_times.mdb
    * travel_time
    * PSites
* fvs
  * data/<variant>/FVSOUT_....mdb (fvs input and output files are written here)
  * data/<variant>/BiosumCalc/<variant>_<rx>TREE_CUTLIST.mdb
    * FVS_tree (volume and biomass values calculated within FIA equations)
  * db
    * PREPOST_FVS_SUMMARY.ACCDB (FVS output)
    * PREPOST_FVS_POTFIRE.ACCDB
    * PREPOST_FVS_COMPUTE.ACCDB
    * PREPOST_FVS_STRCLASS.ACCDB
* OPCOST
  * Input/OPCOST_Input_P....accdb (inputs and outputs from OpCost; Optional chipping costs and ideal)
* processor
  * $scenario/db
    * scenario_results.mdb
      * harvest_costs (per acre costs summarized by stand, package, rx, and rxcycle)
      * tree_vol_val_by_species_diam_groups
  * db/scenario_processor_rule_definitions.mdb (rules used by processor, configuration data copied from db\master.mdb)
* core
  * $scenario/db
    * scenario_results.mdb
      * product_yields_net_rev_costs_summary_by_rxpackage
      * product_yields_net_rev_costs_summary_by_rx
      * stand_costs_revenue_volume_sum_by_rxpackage
      * stand_costs_revenue_volume_by_rx
      * tree_vol_val_sum_by_rxpackage
      * tree_vol_val_sum_by_rx