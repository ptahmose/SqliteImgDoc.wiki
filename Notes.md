convert CZI to Sqlite-Image-Doc:

` ConvCZI.exe -i  Example_TMA1_Zeb1_SPRR2_Ck19_S100-1-1-1-1.czi  -o Example.db`

[DB Browser for SQLite](https://sqlitebrowser.org/)

`EXPLAIN QUERY PLAN `
`SELECT * FROM TILESINFO WHERE Dim_S=8`

`CREATE INDEX idx_C ON [Examples].[TILESINFO] (Dim_C)`



