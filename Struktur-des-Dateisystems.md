Das Dateisystem besteht aus dem **Superblock**, der **DMAP**, der **FAT** (File Allocation Table), dem **Root-Bereich** und dem **Datenbereich**.

## Superblock
Der Superblock enthält generelle Dateisysteminformationen.
Diese Informationen sind der Inhalt des Structs **Superblock** in **structs-myfs.h**:
```
 fileSystemSize; // Die gesamte Größe des Dateisystems (Daten und Metadaten)
 emptySpaceSize; // Der aktuelle freie Speicherplatz in Blöcken
 maximumStorageSize; // Der maximale Speicherplatz in Blöcken

 dmapStart; // Der Start-Block der DMAP
 fatStart; // Der Start-Block der FAT
 rootStart; // Der Start-Block des Root-Bereichs
 dataStart; // Der Start-Block der Daten

 dmapSize; // Die Anzahl der DMAP-Blöcke
 fatSize; // Die Anzahl der FAT-Blöcke
 rootSize; // Die Anzahl der Root-Blöcke (Ein Block pro Metadaten)
 dataSize; //  Die Anzahl der Datenblöcke
```