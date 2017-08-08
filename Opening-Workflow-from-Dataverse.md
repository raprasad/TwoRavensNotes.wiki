
These steps represent the TwoRavens browser (JS) calls after a user clicks "Explore" from this Dataverse page:
  - https://dataverse.harvard.edu/file.xhtml?fileId=3042447&datasetVersionId=127999

---


### 1. Request Preprocess JSON results from Dataverse

  - example url: https://dataverse.harvard.edu/api/access/datafile/3042447?key=&format=prep
  - app_ddi.js 
      - variable name: `pURL`
  - data saved?  stored in memory for session?
  - Examples:
     - [Production Preprocess data](https://github.com/raprasad/TwoRavensNotes/wiki/example-of-preprocess-result-file)
     - [Dev Preprocess data](https://github.com/raprasad/TwoRavensNotes/wiki/example-preprocess-(dev))

### 2. Request DDI from Dataverse

  - example url: https://dataverse.harvard.edu/api/meta/datafile/3042447
  - UI file: `app_ddi.js` 
      - variable name: `metadataurl`
      - wrapped into request as: `zparams.zmetadataurl=metadataurl;`
  - rook file: `rookdata.R`
      - variable name: `metadataurl`
      - `metadataurl=everything$zmetadataurl`
      - added to config list as `metadata`: `config=list(metadata=metadataurl,user=username,data=datanm)`
  - data saved?  stored in memory for session?
  - [Example DDI](https://github.com/raprasad/TwoRavensNotes/wiki/Example-DDI)

### 3. Load Zelig models from Rook

  - static list from a JSON file
  - example url: https://rserve.dataverse.harvard.edu/dataexplore/data/zelig5models.json
  - View [JSON Example](https://github.com/raprasad/TwoRavensNotes/wiki/Example-Zelig-Models-List)

### 4. Load Zelig choice models from Rook
  - static list from JSON 
  - example url: https://rserve.dataverse.harvard.edu/dataexplore/data/zelig5choicemodels.json
  - View [JSON Example](https://github.com/raprasad/TwoRavensNotes/wiki/Example-Zelig-Choice-Models-List)
 
### 5. Send Request from gui.html to Rook App

  - example url: https://rserve.dataverse.harvard.edu/custom/dataapp
  - form data:
      ```json
        {"zdata":"WinnerTakesItAllData1.tab","zedges":[["neighb","idresp"],["idresp","w1_byear"]],"ztime":[],"znom":[],"zcross":[],"zmodel":"","zvars":["idresp","neighb","w1_byear"],"zdv":[],"zdataurl":"https://dataverse.harvard.edu/api/access/datafile/3042447?key=","zsubset":[["",""],[],["",""]],"zsetx":[["",""],["",""],["",""]],"zmodelcount":0,"zplot":[],"zsessionid":"","zdatacite":"Marien, Sofie, Kern, Anna, 2017, \"Replication Data for \"The Winner Takes it All: Revisiting the Effect of Direct Democracy on Citizens’ Political Support\"\", doi:10.7910/DVN/WKQTNZ, Harvard Dataverse, V1, UNF:6:EWcVJDciGTUdTHj8SIV5ig=="}
      ```
  - View [JSON example formatted](https://github.com/raprasad/TwoRavensNotes/wiki/Initial-info-sent-to-rook)

  - **Response from Rook**
    - setting of session id
        ```json
            {"sessionid":["76d3446f-7157-4d87-b1e0-2bf22ab10787"]}
        ```

