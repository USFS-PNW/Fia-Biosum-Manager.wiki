### master.db
1. Write conversion routines for tables in this database so we have a SQLite version to use for updating downstream processes (cond, plot, sitetree, tree)
2. POP tables don't need to be migrated. master.mdb is used as a temp database to manage the tables when plots are loaded. Move this to a temp SQLite database.
3. Does biosum_pop_stratum_adjustment_factors need to be converted? I think this is a worktable for calculating condprop when plots are loaded. Can be recreated when plots load
4. Add new FIADB table (PLOTGEOM) to this database.  

