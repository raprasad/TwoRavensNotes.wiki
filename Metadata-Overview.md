(from Vito's email)

See "Data Cleaning Operations" in the Wiki.

## Types: 

This is where the various "types" will be applied. The arc tags are now reserved for model-specific things (eg fixed effects). 
Types include: 
  - location
  - date
  - level of measurement
  - currency
  - string/float/int
  - count
  - binary,
  - perhaps more. 

A variable does not need to be only one of these things, and **will often be more than one** (both "string" and "location"). 
  - We'll also allow users to specify a date format and a location resolution (state, city, country, other). 

See google converter for background: e.g. https://www.google.com/search?q=google+converter+units&rlz=1C5CHFA_enUS756US756&oq=google+converter+units&aqs=chrome..69i57j0j69i60j0l3.4408j0j7&sourceid=chrome&ie=UTF-8
  - Users may want to tag within a dataset

## Recoding

users will often want to recode things.  Examples:
  - reverse the scale so that a coefficient is more easily interpretable. 
  - group two categories together into one
  - dummy out a nominal variable.

## Relabel

Ability to edit:
  - variable level description
  - category descriptions

For example, with survey data, we have 1-5, where each number means something (eg "strongly disagree").

## Missing data: 

Users can:

  - Tell the system which values are missing for this observation, or 
  - Specify the entry that means missing (eg "-99").

I don't know that we want to allow for multiple imputation here. I see that, along with matching, as more of a research design manipulation than a variable-level thing.

## Outliers:

Preprocess should automatically detect outliers for a variable, but users could also describe values as outliers. They can do this by:
  - brushing a distribution, 
  - manually tagging a value as an outlier, 
  - or both. 

This is for the type of outlier that appears to sit outside the regular distribution of a variable, not the "outlier" that is a heavily weighted observation in a regression.

## Transformations: 

Transforming variables could happen inside this overlay as well. Since recoding often involves creating a new variable, it makes sense to allow for various transformations to a variable to occur in here. Perhaps this is as simple as moving the transform box into the overlay, or duplicating it. 
