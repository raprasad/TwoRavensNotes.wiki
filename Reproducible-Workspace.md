The application will likely have multiple pages--not only the main workspace views.

### Issue

Anytime the main workspace page is reloaded or another page is visited** (help/about/mydata/etc), the state of the workspace is lost

### Approach (1st thoughts)

Allow the workspace spheres and relationships to be reproduced/reconstituted during a current session.

Save workspace state within session info.  
    
|#|GUI Element(s)|Data to Save|Note|
---|---|---|---
|1|Selected spheres|selected variables|note how 1st three spheres are chosen|
|2|sphere position|is this done elsewhere?|which x/y coordinates should be saved?|
|3|Edges, dependent variables|edges|now how edges captured for zelig requests|
|4|Subset histograms|currently in transformed file|Should this be output to a new preprocess file?  What is the best way to persist this in a session?|

#### Actions that trigger saving session state
  - Selecting a variable for the workspace
  - Selected a dependent variable
  - Saving edges
  - Subsetting (potentially)
  - Selecting a model (e.g. redo highlight)
  - Saving state of window panes/tabs

---

#### **Likely pages within the application include:
  - login page
  - account creation page
  - account profile page (view/edit)
  - help page
  - about page
  - "my data" type of page
     - listing of workspaces
       - action history
     - listing of datasets
  - D3M related pages
  - admin pages

