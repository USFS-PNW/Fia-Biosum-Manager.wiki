Form name: uc_fvs_output.cs  

Three prerequisites to writing output:

1. Define PRE/POST Table SeqNum (uc_fvs_output_prepost_seqnum.cs)  
1. Translate FVS Alpha Code to FIA Numeric Code (no user input)  
1. Pre-processing Audit Check (no user input)

Appending FVS output data  
* Note: this process has debug logging configured; Looking at a successful log may be a good way of stepping through the process  
* RunAppend_Start puts up progress indicator; Wraps around RunAppend_Main  
* RunAppend_Main
  * For each row in FVS out data window
    * RxTools.LoadFVSOutputPrePostRxCycleSeqNum (RxTools in uc_rx_list.cs)  
    * RxTools.CreateFVSOutputTableLinks
    * CreatePotFireTables
    * CreatePrePostSeqNumMatrixTables
    * RunAppend_CreatePREPOSTDbFileAndTableLinks
    * RunAppend_UpdatePrePostTable
    * RunAppend_UpdateFVSTreeTable
    * If successful  
        Set clean up flag ("UPDATE FVS_CASES SET BIOSUM_Append_YN='Y'"  
      Else  
        RunAppend_DeleteVariantRxPackageFromPrePostTables  
    * RunAppend_CloseDbConnections  
    * Compact and repair databases  
* FVSRecordsFinished
