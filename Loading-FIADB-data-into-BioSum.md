# DATABASE
* UI and code contained in uc_plot_input.cs 
* Note: code contains branching for IDB plots which are no longer used; Only using where rdoFIADB.Checked==true
* btnFilterNext_Click does some preliminary loading
    * Note: there is a separate path for text files; ignoring for now
    * LoadMDBFiadbPopEvalTable initial load of population data so that you can filter
    * FIADBLoadInv populates the plot data input table so you can choose which plots to load
* btnFIADBInvAppend_Click finishes load for no filter and filter by file
    * LoadMDBFiadbPopFiles wraps around mdbFiadbInputPopTables; business logic in mdbFiadbInputPopTables, wrapper function
      contains threading code
* btnFilterByStateFinish_Click finishes load for filter by state and county
    * BuildFilterByStateCountyString builds m_strStateCountySQL string
    * LoadMDBPlotCondTreeData_Start wraps around LoadMDBPlotCondTreeData_Process; logic in LoadMDBPlotCondTreeData_Process
    * When LoadMDBPlotCondTreeData_Process completes a summary message box pops reporting the number of records added
* Note: there are other functions that call LoadMDBPlotCondTreeData_Start so the aforementioned path is not the only path
  to load data from this form. The majority of the logic to load is in LoadMDBPlotCondTreeData

# FVS MODULE
* Create FVS Input (uc_fvs_input.cs)
* btnExecuteAction_Click (if FVS INPUT TEXT FILES selected)   
  * AppendRecords
    * Create fvs_input object passing in project directory and progress indicator  
    * For each checked line in FVS Input UI table (FVS variant)   
      * Pass Data Directory and variant to Start function (fvs_input.cs)