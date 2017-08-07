Run the chosen zelig model based on the chosen variables and their relationships in the workspace.

Note: Eventually the R histogram images should be decoupled from the R service calls.  
  - e.g. Send only the data and recreate the histograms in D3 
  - Or can leave as is b/c R histograms are served over a separate url then the calls to scripts....

### Logic checks:
  - Is the model in Zelig currently available/running?  (e.g. Did it pass unit tests?)
  - Are the variables and their types appropriate for the chosen model--it's easy for novices to select anything and have an unfriendly error message
  - Eventual: suggest models based on a view of the data



