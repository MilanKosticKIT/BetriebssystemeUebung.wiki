## Struktur
Um Dateien in das Dateisystem zu kopieren ist folgender Ablauf nötig:

![Ablaufdiagramm](https://github.com/MilanKosticKIT/BetriebssystemeUebung/blob/master/bilder/Ablaufdiagramm.png)

## Methoden
* ``void getStats(char* path, fileStats* fs);`` (--> blockCount?)  
Liest die Metadaten aus einer Datei mit dem Pfad ``path`` und speichert diese in dem struct ``fileStats fs``  
* ``bool isFreeSpace(uint64_t blockCount)``  
Gibt zurück, ob genug Speicherplatz im Dateisystem vorhanden ist, um die neue Datei zu speichern.  
* ``void readNextBlock(char* path, char* block)``  
Liest von der Eingabedatei die nächsten Bytes aus, die in einen Block passen.
* ``void getFreeBlock(uint32_t* free Block)``  
Siehe [DMAP](https://github.com/MilanKosticKIT/BetriebssystemeUebung/wiki/DMAP).  
Speichert die erste freie Adresse in ``freeBlock``.
Gibt >= 0 zurück, wenn erfolgreich, -1 bei einem Fehler.
* ``void write Block(char* block)``  
Schreibt den aktuell aus der Datei gelesenen Block in das Dateisystem.
* ``void updateRoot(fileStats fs)``  
Aktualisiert den Root-Bereich mit den Metainformationen ``fileStats fs`` der Datei.  
Um den ersten Block herauszufinden kann ``getFreeBlock(uint32_t* free Block)`` aufgerufen werden.
* ``void updateDMAP(uint16_t address)``  
Aktualisiert die DMAP.
* ``void updateFAT(uint16_t address)``  
Aktualisiert die File-Allocation-Table.
* ``void updateSuperblock(filestats fs)``  
Aktualisiert den Freien Speicherplatz im Superblock. Hierzu wird die Dateigröße aus den Metainformationen genommen.
* ``void writeAllOnDisk()``  
Ruft alle Methoden auf, um die Verwaltungsstrukturen auf die Festplatte zu schreiben.
  * ``writeSuperblock()``
  * ``writeDMAP()``
  * ``writeFAT()``
  * ``writeRoot()``