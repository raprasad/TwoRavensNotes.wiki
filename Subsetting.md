Script: `rooksubset.R`

Subsetting is accomplished by "brushing" the histograms of the variables.

### Actions:
  - Rewrites the current data file based on the new subset (row selection) 
  - Returns a link to a preprocess file containing all variables

### Thoughts:

What is best method to capture subset steps and history in order to recreate a transformed dataset?

  - Off the cuff:
    - Capture service calls to various R services, TA2 services, and possibly python services?
      - e.g. With thought of re-running service calls later?
    - Short term/long-term storage of transformed data?
      - Do we store data for authenticated 2R users?
      - If it's a dataverse user, allow person to send steps to Dataverse for later recall/replay?


