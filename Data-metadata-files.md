
# TwoRavens data/metadata files

  1. Preprocess file
  1. Data file (original/transformed)
  1. Overlays (optional/near-future)
  1. Data files - transformed/saved (future)

## 1. Preprocess file

Used to orchestrate opening workspace.  
  - Picks 1st three variables to display in workspace
     - How does it do this?
     - How can we have user-picked or machine picked variables show up 1st?

## 2. Data file

The data file is currently copied to the local system and may be changed in place.
Example:
  - File downloaded from Dataverse to TwoRavens temp directory
  - User subsets one of the variables
  - Rook server rewrites the file based on the subset
 
Note: These buttons reset the space including getting the **original** data file
  - Browser refresh button
  - Refresh icon button at top right of workspace (to left of "Estimate")

## 3. Overlays

- Display user-mediated metadata.  
- See [Metadata Overview](/raprasad/TwoRavensNotes/wiki/Metadata-Overview)

The data owner may include a "default" overlay with her/his chosen variables, their relationships, etc.
