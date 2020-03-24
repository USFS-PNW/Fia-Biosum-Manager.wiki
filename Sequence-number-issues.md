1. It is not possible to append the FVS_COMPUTE table into Biosum.  Furthermore, if it exists in a database you are trying to append, even if you don’t define it as a table with seq nums in the sequential number definition window, the append process fails. In order to append my tables back into Biosum, I needed to rename my FVS_COMPUTE table in each of the FVS output databases. (SL)
2. Define 3 or 4 commonly used sequence number patterns.
  a. There is no default seq number setting for the way that the timing of the default KCP files are set up. (4
cycles of 10 years each). One needs to enter that manually. This includes redefining the default sequence number assignment.
3. There is no way to delete default tables.  So if you don’t produce POTFIRE for example, you will fail the audit, even if you specify that table is not used in the SEQ NUM settings. (SL) The audit occurs in 'Step 3- in FVS Out'. If the base year checkbox is checked, BioSum requires POTFIRE to pass the audit FVS_SUMMARY should be the only required table. 
4. ADO error related to STRUCTURE and POTFIRE tables. Only able to resolve by changing values to “Not Used”. (SL)
5. Enable Base Year processing for all tables except FVS_SUMMARY and FVS_STR_CLASS. Most FFE extensions operate in the same manner as POTFIRE. Consider making this the default. (issue #207)
6. Need a way to apply sequence numbers to ALL packages after applying only to specific packages. If you remove all packages and try to save, BioSum crashes. (issue #207)
7. Allow editing Sequence number definitions with Assignments window open (issue #32)
8. Cancel function does not really cancel. This button should restore the original values on the screen. Currently you have to close the screen and go back in to get the original values back.
