The database contains the following tables:

[[/images/databasetables.PNG]]

| table  | content |
| ------ | -- |
| SqliteImgDoc_Master | This table contains a global description about the documents found inside the database. 
                        It is the first table to be looked at when discovering a document |
| TILESINFO | In this table we find the descriptions of all tiles which make up the document. 
              The name of this table is given in the 'SqliteImgDoc_Master'-table|