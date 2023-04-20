BioSum maintains data in the following six directories (the frcs directory is no longer used):
* db
  * master.mdb contains data imported from FIADB
    * cond, plot, and tree
  * ref_master.mdb
    * tree_species (crosswalks FIA to FVS species by variant)
  * fvsmaster.mdb
    * rx...(user-specified prescriptions and rxpackages)
    * fvs_output_prepost_seqnum... (pre-post sequence numbers for each cycle)
  * project.mdb\datasource (lists names and locations of project tables)
* gis
  * db/gis_travel_times.mdb
    * travel_time
    * PSites
* fvs
  * FVSOut.db (output from FVS online. Currently not directly ingested by BioSum)
  * data\$variant\FVSOUT_....mdb (generated from FVSOut.db; BioSum consumes data from these tables when ingesting FVS Data)
  * data\$variant\BiosumCalc\$variant_$rxTREE_CUTLIST.mdb
  * data\FVSOUT_TREE_LIST.db
    * FVS_CutTree (volume and biomass values calculated by FICS)
    * FVS_InForestTree (optional)
  * db
    * PREPOST_FVS_SUMMARY.ACCDB (FVS output after consumed by BioSum; Contains all variants)
    * PREPOST_FVS_POTFIRE.ACCDB
    * PREPOST_FVS_COMPUTE.ACCDB
    * PREPOST_FVS_STRCLASS.ACCDB
* OPCOST
  * Input\OPCOST_Input_P....accdb (inputs and outputs from OpCost; Optional chipping costs and ideal)
* processor
  * $scenario\db
    * scenario_results.mdb
      * harvest_costs (per acre costs summarized by stand, package, rx, and rxcycle)
      * tree_vol_val_by_species_diam_groups
  * db\scenario_processor_rule_definitions.mdb (rules used by processor, configuration data copied from db\master.mdb)
* optimizer
  * $scenario\db
    * optimizer_results.accdb
      * all_cycles_best_rx_summary
      * econ_by_rx_cycle
      * econ_by_rx_utilized_sum