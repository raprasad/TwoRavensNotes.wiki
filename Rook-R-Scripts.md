(updated 8/7/2017)

## Rook overview

### rookdata.R

- writing dataverse file

### rookprivate.R

- Functions for differential privacy.  

### rookselector.R

- 1st pass; early work toward a recommendation engine.  Not active right now.  For certain models, would cycle through adding different variables and see if output is improving.  Slowly accumulate.  Something possibly for a queue.

### rooksource.R

- spools up system

### rooksubset.R

- "subset" button; creates new version of file.  Can take processing time

### rooktransform.R

- Build new variables as functions of old variables.  e.g. have income, build log(income) as new var.  build new var and adds to bottom of list

### rookutils.R

- Utilities

### rookwrite.R

- maybe making history file

### rookzelig.R

- Runs stats models via Zelig

### rookzeligrestart.R

- Restart local mode rooksource.R; stop httpd server; reloads rook source; starts server;

