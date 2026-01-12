### master.db
1. Write conversion routines for tables in this database so we have a SQLite version to use for updating downstream processes (cond, plot, sitetree, tree). --DONE
2. POP tables don't need to be migrated --DONE
3. Biosum_pop_stratum_adjustment_factors does not need to be converted for existing projects. It is a worktable for calculating condprop when plots are loaded. It will persist for projects created in v5.12.0 or later. --DONE
4. issue #318: Rename plot.fvsloccode to plot.fvs_loc_cd. Add RDDISTCD to plot. Set plot.gis_yard_dist_ft based on plotgeom.RDDISTCD. --DONE
4. Remove 'Plot FVS Variants' when issue #318 is complete --DONE
5. Convert Datasource.getVariants() when plot table in SQLite -- DONE

### Plot Data button
1. All BioSum tables moving to SQLite (cond, plot, sitetree, tree) --DONE
2. master.mdb is used as a temp database to manage the POP tables when plots are loaded. Move this to a temp SQLite database. --DONE
3. issue #329: Set tree.spcd to 998 'other hardwood' if it is 4 digits long --DONE
4. issue #375: Start logging the settings used when loading plots to a database table and text file --DONE
5. issue #318: Add plotgeom table to initial Plot Data screen --DONE

### project.db
1. **contacts table. Has a screen associated with it. REMOVE FROM UI AND ALL SUPPORTING FORMS**
2. **datasource table. Add all of the table_type as constants in DataSource.table_types. Version_control code to update locations for tables that are moving. This will probably be incremental as the tables are moved.**
3. **project table. Used when project is created. This appears to be isolated but needs further investigation**
4. **user_config table. Appears to manage the personal directory. Discrete task**
5. **Scan and Synchronize Project Root Folder tool. Update to use project.db instead of project.mdb. Also needs to look for Processor and Optimizer data sources in SQLite db instead of Access**


### personal_project_links_and_notes.mdb
1. **REMOVE FROM UI AND ALL SUPPORTING FORMS**
2. **Contains tables: links_category, links_repository, notes**
3. **Backs uc_project_document_links.cs, uc_project_notes.cs**
4. **Remove references from project creation logic**

### shared_project_links_and_notes.mdb
1. **REMOVE FROM UI AND ALL SUPPORTING FORMS**
2. **Contains tables: links_category, links_repository, notes**
3. **Stored at a selected location**
4. **Backs uc_project_document_links.cs, uc_project_notes.cs**

### ref_master.db
1. tree_species table. Multiple dependencies throughout application including Plot Data, FVSIn, FVSOut, and Processor. This table was replaced with fia_tree_species_ref and no longer exists. -- DONE
2. Start distributing with BioSum application. -- DONE **Stop distributing ref_master.accdb** (Lesley)
3. issue #318: New road_class_to_ft_xref table. Initial values supplied by Jeremy. This is the only table in ref_master.db. Distribute table by copying from application install\db directory. --DONE

### biosum_ref.db
1. FIA_TREE_SPECIES_REF table. Multiple dependencies including Plot Data, FVSIn, FVSOut,Tree Species audit/edit and Processor -- DONE
2. TreeMacroPlotBreakPointDia table. Migrate from project-level ref_master.mdb. This is a look-up table so we don't need version_control for each project table. -- DONE
3. There is a utils.mdb that lives in the Biosum install directory. It contains a reference table of states that is used to populate a combobox on the contacts screen. Move this table to biosum_ref.db --DONE. Remove references to utils.mdb--DONE. **Contacts screen is going away. Remove the states table from biosum_ref.db (when Contacts functionality is gone).** 

### Tree Troubleshooter
1. db\treesample.accdb lives in the application install directory. Convert to SQLite and relocate to AppData directory --DONE
2. Used by Tree Troubleshooter --DONE
3. Start distributing with BioSum application. Stop distributing db\treesample.accdb --DONE
4. Revisit updating FVSCreatedTrees balive=fvs_summary.BA (BuildInputTableForVolumeCalculation_Step2a). It's currently being skipped because the FVS Out tables moved (Pulling from FVS_PRE_SUMMARY table) --DONE
5. **issue #409: Update treesample table to calculate volumes and biomasses from FIA-TVBC calculator** (Lesley)

### datasource.cs
1. Remove CreateMDBAndTableDataSourceLinks() including references. We'd rather manage the table links for each database connection. -- DONE
2. CreateScenarioRuleDefinitionTableLinks() and variations. This should no longer be needed because all the definitions are in the same database. -- DONE
3. **populate_datasource_array(). We already have a populate_datasource_array_sqlite(). Make sure it's good and sub it for populate_datasource_array() when project.mdb is converted**
4. SetPrimaryIndexesAndAutoNumbers(). Delete all versions. Also will need to remove some calling references -- DONE
5. **UpdateDataSourcePath(). Convert to SQLite when project.mdb is converted.**
6. **ValidateDataSources(). Remove all MS Access references**

### uc_datasource.cs
1. Convert to SQLite. Display properties of SQLite table --DONE
2. Manage Tables button goes away. Rename 'Manage SQLite Tables' to 'Manage Tables' --DONE
### The following tasks are done for the scenario data source and need to be duplicated for the project data source screen ###
3. **Keep the 'Get An SQLite Db File and Table' button**
4. **Remove all ado, dao, and oledb references from form**

### Tree Species audit screens
1. uc_processor_tree_spc.cs, uc_processor_tree_spc_edit.cs (form shared by FVS and Processor) --DONE
2. Update loadvalues() --DONE
3. Update audit() --DONE
4. Update edit functions --DONE
5. issue #381: Fix queries in btnView_Click() method. See Jeremy's detailed comments on issue #381. Particularly related to the Processor version of this audit. --DONE

### FVS Input
1. Update loadvalues(). Depends on master.db --DONE
2. Update FVSIn.db creation process (includes siteIndex). Depends on master.db  --DONE

### FVS Output
1. Update loadvalues(). Depends on master.db --DONE
2. Pre-processing audit. Update Validate_FVSTreeId() (depends on master.db) --DONE
3. Append FVS Out. Numerous references to tables in master.db. Also uses FIA_TREE_SPECIES_REF --DONE
4. Post-processing audit. Numerous references to tables in master.db and lots of complex queries --DONE
5. Write FVS_InForest Table. Dependencies on master.db tables for compiling information to send to FCS. Updates will be similar to generating the Cut_List table in Append FVS Out. --DONE

### Processor
1. Tree Species Groups: Dependencies on tree_species table and master.tree --DONE
2. Additional Harvest Costs: Dependency on cond table --DONE
3. Run Processor: loadValues() dependency on plot table, processor module queries tables in master.db --DONE

### Optimizer
1. User-Defined Plot and Cond filters: dependency on plot and cond tables -- DONE
2. Run Optimizer: determining valid, effective, and optimizer scenarios dependency on plot and cond tables --DONE
3. issue #385: Add validation for missing tiebreaker values --DONE

### Version control
1. **Clean up as much as possible eliminating functions for old versions and ado, dao references (Lesley)**
