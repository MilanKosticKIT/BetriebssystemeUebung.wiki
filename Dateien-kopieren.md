## Struktur
Um Dateien in das Dateisystem zu kopieren ist folgender Ablauf nötig:

![Ablaufdiagramm](https://github.com/MilanKosticKIT/BetriebssystemeUebung/blob/master/bilder/Ablaufdiagramm.png)

## Methoden
Hier sind der genaue Ablauf und die verwendeten Methoden beschrieben:

* ``void getStats(char* path, fileStats* fs);`` (--> blockCount?)  
Liest die Metadaten aus einer Datei mit dem Pfad ``path`` und speichert diese in dem struct ``fileStats fs``
