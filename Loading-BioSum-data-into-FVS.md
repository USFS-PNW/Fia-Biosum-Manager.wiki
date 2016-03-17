FVS MODULE
* Create FVS Input screen (uc_fvs_input.cs)
* btnExecuteAction_Click (if FVS INPUT TEXT FILES selected)   
  * AppendRecords
    * Create fvs_input object passing in project directory and progress indicator  
    * For each checked line in FVS Input UI table (FVS variant)   
      * Pass Data Directory and variant to Start function (fvs_input.cs)  
        * CreateSLF (Site Index)  

        * CreateFVS  
          * load up the spcd conversion table into an array (SELECT spcd, fvs_input_spcd, fvs_species from 
            TREE SPECIES table)  
          * load up any previously assigned fvs_tree_id's into a table