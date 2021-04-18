The database contains the following tables:

[[/images/databasetables.PNG]]

| table  | content |
| ------ | -- |
| SqliteImgDoc_Master | This table contains a global description about the documents found inside the database. It is the first table to be looked at when discovering a document |
| TILESINFO | In this table we find the descriptions of all tiles which make up the document. The name of this table is given in the 'SqliteImgDoc_Master'-table.|
| TILESDATA | This table contains the bitmap data making up the tiles. The name of this table is given in the 'SqliteImgDoc_Master'-table.|
| TILESPATIAL_index | A virtual table required for the [spatial index](https://sqlite.org/rtree.html), containing the bounding boxes of the items (or tiles). The name of this table is given in the 'SqliteImgDoc_Master'-table.|

## The SqliteImgDoc_Master table

[[/images/MASTER_table.PNG]]

## The TILESINFO table

The following shows the mandatory columns:
[[/images/TILESINFO-table.PNG]]

| column  | denotation | type |
| ------ | -- | -- |
| TilePosX | The x-coordinate of the top-left corner of the tile (in pixel coordinate system). | DOUBLE|
| TilePosY | The y-coordinate of the top-left corner of the tile (in pixel coordinate system). | DOUBLE|
| TilePosWidth | The logical width of the tile (in pixel coordinate system). | DOUBLE|
| TilePosHeight | The logical height of the tile (in pixel coordinate system). | DOUBLE|
| PyramidLevel | The pyramid level of the tile. | INTEGER(1)|
| TileDataId | The id of the corresponding row in the TILESDATA table. | INTEGER(8)|
| Dim_? | The coordinates of the tile for the various dimensions | INTEGER(4) |

## The TILESDATA table

[[/images/TILESDATA_table.PNG]]

| column  | denotation | type |
| ------ | -- | -- |
| Pixelwidth | Width of the bitmap in pixels | INTEGER(4) |
| Pixelheight | Height of the bitmap in pixels | INTEGER(4) |
| Pixeltype |  <ul><li>1 &#8594; Gray8</li><li>2 &#8594; BGR24</li><li>3 &#8594; GRAY16</li><li>4 &#8594; BGR48</li><li>5 &#8594; GRAYFLT32</li></ul> | INTEGER(1) |
| Datatype | The representation of the bitmap. The following values are defined:<br/><ul><li>0 &#8594; the bitmap is all zero</li><li>1 &#8594; uncompressed bitmap</li><li>2 &#8594; JPGXR compressed bitmap</li><li>32 &#8594; uncompressed brick</li></ul> | INTEGER(4)|
| Data_BinHdr| Binary datatype-specific header - must contain all information required to generate an uncompressed bitmap from the Data-blob. | BLOB(32) |
| Data | Binary data blob containing the bitmap. | BLOB |