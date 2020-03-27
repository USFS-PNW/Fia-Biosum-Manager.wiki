1. It is not possible to append the FVS_COMPUTE table into Biosum.  Furthermore, if it exists in a database you are trying to append, even if you don’t define it as a table with seq nums in the sequential number definition window, the append process fails. In order to append my tables back into Biosum, I needed to rename my FVS_COMPUTE table in each of the FVS output databases. (SL)
2. Define 3 or 4 commonly used sequence number patterns. There is no default seq number setting for the way that the timing of our default KCP files are set up. (4 cycles of 10 years each). One needs to enter that manually. Need a way to easily identify these patterns through the interface. Option 1 or 2 doesn't provide enough information. Maybe a description box?
3. Allow the analyst to identify/assign the desired "default" seq number pattern. Currently this is fixed to fvs_summary.
4. Revisit the list of default tables. Jeremy suggests FVS_SUMMARY should be the only required table. 
5. Revisit validation under 'Step 3- in FVS Out'. Currently checks for base year FVS output if base year checkbox is selected for FVS_POTFIRE. This needs to be expanded to any tables that are using base year. 
6. ADO error related to STRUCTURE and POTFIRE tables. Only able to resolve by changing values to “Not Used”. (SL)
7. Enable Base Year processing for all tables except FVS_SUMMARY and FVS_STR_CLASS. Most FFE extensions operate in the same manner as POTFIRE. Consider making this the default. (issue #207)
8. Need a way to apply sequence numbers to ALL packages after applying only to specific packages. If you remove all packages and try to save, BioSum crashes. (issue #207)
9. Allow editing Sequence number definitions with Assignments window open (issue #32)
10. We have 2 buttons that say 'View Sequence numbers'. I think they do 2 different things. One allows the user to preview how sequence numbers work. The other displays the actual sequence numbers. Do we need the first one? If we keep both they should have 2 different names.
11. Cancel function does not really cancel. This button should restore the original values on the screen. Currently you have to close the screen and go back in to get the original values back.
12. The interface to 'Add Custom' allows me to add a table to the list that is already on the list. Need to either exclude tables from the pick list or validate when you try to add twice.
13. How is the list of tables for custom sequence number assignments compiled? Would be nice to have in alphabetical order.
14. Should tree-level tables be on the list? 

