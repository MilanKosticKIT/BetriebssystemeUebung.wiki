Die DMAP beschreibt den Status der Datenblöcke, nämlich ob diese leer sind oder einen Inhalt haben.  
Die Größe der DMAP beträgt 16 Blöcke (Block 1-16).  
Für jede Adresse bzw. Datenblock gibt es einen Eintrag in der DMAP und zwar 0, wenn der Block leer ist und 1 wenn der Block beschrieben wurde.

#### Methoden:  

* ``void readDMAP(char** dmap);``  
Liest die DMAP von der Festplatte und speichert diese in ``dmap``.

* ``void writeDMAP();``  
Speichert die DMAP auf der Festplatte.

* ``void setPointInDMAP(u_int16_t setAddress);``  
Speichert einen Block als beschrieben.

* ``void clearPointInDMAP(u_int16_t setAddress);``  
Setzt einen Block als leer.

* ``bool isAdressFull(u_int16_t blockNo);``  
Gibt zurück, ob eine Adresse schon beschrieben wurde.  
``true`` wenn beschrieben, ``false`` wenn leer.

* ``int findFreeBlockDMAP(uint32_t* freeBlock);``  
Speichert die erste freie Adresse in ``freeBlock``.  
Gibt >= 0 zurück, wenn erfolgreich, -1 bei einem Fehler.