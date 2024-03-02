# Line Sectors

## Sector's Branch Levels

The sector's branch level is derived from the sector's first node `LineId`. The level's number equals the number of parts (separated by dots) in the LineId string.

If the `LineId` is **"1"** or **"2"**, then the branch level equals **1**.  If the `LineId` is **"1.1"** or **"2.5"**, then the branch level equals **2**, and so on.

The first sector starts with the root node (`NodeId` = 0) representing the starting position. Its `LineId` is assigned value "1" i.e. branch level **1**. If the next node in the Study View has no siblings (e.g. representing move `1.e4`) it will also appear in this sector.

However, if the Study View starts with siblings (e.g. `1.e4` and `1.d4`) then they will be placed in the next (child) sector. The nodes' NodeIds will be `1.1` and `1.2` respectively, hence the branch level will be **2**.

## Stem Line

The term `Stem Line` refers to the sequence of nodes from the first one (which is the child of node 0) to the first fork. If the first node is a fork itself then there is no `Stem Line` in the view.

## Index Depth and Levels

The `Index Depth` determines how many levels of indexing will be applied.

If `Index Depth` is **-1** then there is no indexing at all. If `Index Depth` is **0**, only the `Stem Line` will be shown, if present. If there is no 'Stem Line' no indexing will be present. The program should detect such a situation and not allow setting the `Index Depth` to 0 if there is no `Stem Line`.

If the `Index Depth` is 1, then index entries **A)**, **B)** and possible more, will be present. If `Index Depth` is 2, then we will have the next level with Ids like **A.1)**, **A.2** etc., then **A.1.1)**, **A.1.2**) at the next level and so on.

 