## References
  - [Units excel file](https://github.com/raprasad/TwoRavensNotes/blob/master/docs/convert%20unit.xlsx?raw=true)
  - Python PINT library: http://pint.readthedocs.io/en/0.7.2/tutorial.html
     - [list of prefixes/units](https://github.com/hgrecco/pint/blob/master/pint/default_en.txt)

---

## Context/Possible User Actions

### Convert data in an existing column. 

1. Select data conversion. Examples:
    - kilometers to meters
    - meters to yards
    - Celsius to Farenheit
    - etc, etc, etc
1. Save transformed file
1. Run preprocess stats for the transformed column
1. Updates the user's metadata (not the master metadata)
    
### Convert data and Create a New Column

1. Select data conversion and new column name
1. Populate new column based on data conversion
    - Initially a single column.  
    - Future, the new column could be based on a formula, combination of columns, etc--not just a unit conversion
1. Save transformed file
1. Run preprocess stats for the new column
1. Updates the user's metadata (not the master metadata)