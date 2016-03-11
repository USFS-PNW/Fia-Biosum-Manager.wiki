* UI and code contained in uc_plot_input.cs
* btnFilterNext_Click does some preliminary loading
    * Note: there is a separate path for text files; ignoring for now
    * LoadMDBFiadbPopEvalTable initial load of population data so that you can filter
    * FIADBLoadInv populates the plot data input table so you can choose which plots to load
* btnFIADBInvAppend_Click finishes load for no filter and filter by file
    * LoadMDBFiadbPopFiles wraps around mdbFiadbInputPopTables; business logic in mdbFiadbInputPopTables, wrapper function
      contains threading code
* btnFilterByStateFinish_Click finishes load for filter by state and county
    *
