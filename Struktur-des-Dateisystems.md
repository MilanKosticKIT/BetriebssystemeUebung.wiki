# Struktur des Dateisystems
Das Dateisystem besteht aus dem **Superblock**, der **DMAP**, der **FAT** (File Allocation Table), dem **Root-Bereich** und dem **Datenbereich**.

***

## Superblock
Der Superblock enthält generelle Dateisysteminformationen.
Diese Informationen sind der Inhalt des Structs **Superblock** in **structs-myfs.h**:

