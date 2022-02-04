# Vergleichstest zu Datenübertragungsraten

  * NAS und BaSe befinden sich im gleichen Netzwerk
  * Es wird eine Datei mit etwa 1 GByte übertragen

| Testfall                                      | Durchschnittliche Datenübertragungsrate |
|-----------------------------------------------|-----------------------------------------|
| lokale Kopie (beide HDDs über USB 3.0 am NAS) | ~45MB/s                                 |
| iperf                                         | tbd.                                    |
| sftp                                          | ~10MB/s                                 |
| ftp                                           | tbd.                                    |
| smb                                           | tbd.                                    |
| rsync --daemon                                | tbd.                                    |