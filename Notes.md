convert CZI to Sqlite-Image-Doc:

` ConvCZI.exe -i  Example_TMA1_Zeb1_SPRR2_Ck19_S100-1-1-1-1.czi  -o Example.db`

[DB Browser for SQLite](https://sqlitebrowser.org/)

`EXPLAIN QUERY PLAN `
`SELECT * FROM TILESINFO WHERE Dim_S=8`

`CREATE INDEX idx_C ON [Examples].[TILESINFO] (Dim_C)`


` SELECT id FROM TILESPATIAL_index`
 `WHERE minX>=50000 AND maxX<=60000`
   `AND minY>=30000  AND maxY<=40000`


***


Assuming a database with 1,000,000 -1 tiles, where ![f1] and ![f2]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=T\\in\\{0%20...999\\}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=Z\\in\\{0...499,501...999\\}
