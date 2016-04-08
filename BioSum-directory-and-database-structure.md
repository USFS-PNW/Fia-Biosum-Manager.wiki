BioSum maintains data in the following five directories (the frcs directory is no longer used):
* db
  * master.mdb contains data imported from FIADB
    * cond, plot, and tree
    * tree_species_groups
    * tree_diameter_groups (user-specified classes)
  * ref_master.mdb
    * tree_species (crosswalks FIA to FVS species by variant)
  * fvsmaster.mdb
    * rx...(user-specified prescriptions and rxpackages)
    * fvs_output_prepost_seqnum... (pre-post sequence numbers for each cycle)
* gis
* fvs
  * data/<variant>/FVSOUT_....mdb (fvs input and output files are written here)
  * data/<variant>/BiosumCalc/<variant>_<rx>TREE_CUTLIST.mdb
    * FVS_tree (volume and biomass values calculated within FIA equations)
  * db
    * PREPOST_FVS_SUMMARY.ACCDB (FVS output)
    * 
* processor
* core