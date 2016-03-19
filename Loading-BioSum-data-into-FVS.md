FVS MODULE
* Create FVS Input screen (uc_fvs_input.cs)
* btnExecuteAction_Click (if FVS INPUT TEXT FILES selected)   
  * AppendRecords
    * Create fvs_input object passing in project directory and progress indicator  
    * For each checked line in FVS Input UI table (FVS variant)   
      * Pass Data Directory and variant to Start function (fvs_input.cs)  
        * CreateSLF (Site Index) 
          * Initialize site_index object with these fields: condition table, plot table, tree table, site tree table, tree species table, FVS tree species table
          * Write variety of fields to the SLF file
          * site_index  
            * getSiteIndex consumes data from this query:
              "SELECT p.biosum_plot_id, c.biosum_cond_id, p.statecd ," + 
	      "p.countycd, p.plot, p.fvs_variant, p.measyear," + 
	      "c.adforcd,p.elev,c.condid, c.habtypcd1," +
	      "c.stdage,c.slope,c.aspect,c.ground_land_class_pnw," + 
	      "c.sisp,p.lat,p.lon,p.idb_plot_id,c.adforcd,c.habtypcd1, " +
	      "p.elev,c.landclcd,c.ba_ft2_ac FROM " + this.m_strCondTable + " c," + 
	       this.m_strPlotTable + " p " + 
	      "WHERE p.biosum_plot_id = c.biosum_plot_id AND " + 
	      "ucase(trim(p.fvs_variant)) = '" + this.m_strVariant.Trim().ToUpper() + "';";  
            * If statecd not in (OR, WA, CA) processing stops. Return default values: "@" "@"  
            * These arrays contain the values of all the site index trees on the plot
	       int[] intSIFVSSpecies  
	       int[] intSICount  
	       double[] dblSISum  
	       double[] dblSIAvg  
            * Get all the site index trees that are exist in the current plot+condition; Extract these fields:  
              * CurFIASpecies  
              * intCurAgeDia  
              * intCurHtFt  
              * intCondId  
            * If intCurAgeDia bypass calculating site index  
            * LoadSiteIndexValues (this is where all the equations are) updates SIFVSSpecies and site index for all site index trees  
            * Loop through each species and determine the most frequently occurring site index species
            * Record the average site index for the most frequently occurring species in the .SLF file
        * CreateFVS  
          * load up the spcd conversion table into an array (SELECT spcd, fvs_input_spcd, fvs_species from 
            TREE SPECIES table)  
          * load up any previously assigned fvs_tree_id's into a table