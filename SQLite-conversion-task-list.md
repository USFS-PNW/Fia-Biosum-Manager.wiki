### master.db
1. Write conversion routines for tables in this database so we have a SQLite version to use for updating downstream processes (cond, plot, sitetree, tree). Rename plot.fvsloccode to plot.fvs_loc_cd? Add RDDISTCD to plot?
2. POP tables don't need to be migrated
3. Does biosum_pop_stratum_adjustment_factors need to be converted? I think this is a worktable for calculating condprop when plots are loaded. Can be recreated when plots load
4. Add new FIADB table (PLOTGEOM) to this database?

### Plot Data button
1. All BioSum tables moving to SQLite (cond, plot, sitetree, tree)
2. master.mdb is used as a temp database to manage the POP tables when plots are loaded. Move this to a temp SQLite database.
3. issue #329: Set tree.spcd to 998 'other hardwood' if it is 4 digits long

### project.db
1. contacts table. Has a screen associated with it. Should we migrate this? It is a discrete task
2. datasource table. Add all of the table_type as constants in DataSource.table_types. Version_control code to update locations for tables that are moving. This will probably be incremental as the tables are moved.
3. project table. Used when project is created. This appears to be isolated but needs further investigation
4. user_config table. Appears to manage the personal directory. Discrete task

### personal_project_links_and_notes.db
1. Distributed with the application from the db folder
2. Contains tables: links_category, links_repository, notes

### ref_master.db
1. tree_species table. Multiple dependencies throughout application including Plot Data, FVSIn, FVSOut, and Processor

### biosum_ref.db
1. fvs_tree_species table. Multiple dependencies including Plot Data, FVSIn, FVSOut, and Processor
2. FIA_TREE_SPECIES_REF table. Multiple dependencies including Plot Data, FVSIn, FVSOut,Tree Species audit/edit and Processor
3. fiadb_fvs_variant table. This might go away if we get the information from plotgeom
4. TreeMacroPlotBreakPointDia table. Migrate from project-level ref_master.mdb. This is a look-up table so we don't need version_control for each project table.

### Personal project links and notes
1. personal_project_links_and_notes.mdb. Stored in a folder at project root under a folder named project creator's Windows user name


