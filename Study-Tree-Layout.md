# Line Sectors

## Sector's Branch Levels

The sector's branch level is derived from the sector's first node `LineId`. The level's number equals the number of parts (separated by dots) in the LineId string.

If the `LineId` is **"1"** or **"2"**, then the branch level equals **1**.  If the `LineId` is **"1.1"** or **"2.5"**, then the branch level equals **2**, and so on.

The first sector starts with the root node (`NodeId` = 0) representing the starting position. Its `LineId` is assigned value "1" i.e. branch level **1**. If the next node in the Study View has no siblings (e.g. representing move `1.e4`) it will also appear in this sector.

However, if the Study View starts with siblings (e.g. `1.e4` and `1.d4`) then they will be placed in the next (child) sector. The nodes' NodeIds will be `1.1` and `1.2` resepectively, hence the branch level will be **2**.