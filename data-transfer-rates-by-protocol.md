# Vergleichstest zu Datenübertragungsraten

- NAS and BaSe are in the same LAN network
- Cases:
  1. one 1GB file
  2. a bunch of files with about 1GB in total

| Testfall                                      | Transfer rate 1GB File | Transfer rate bunch |
|-----------------------------------------------|-----------------------------------------|--|
| lokale Kopie (beide HDDs über USB 3.0 am NAS) | ~45MB/s                                 |tbd. |
| iperf                                         | tbd.                                    |tbd. |
| sftp                                          | ~10MB/s                                 |tbd. |
| ftp                                           | tbd.                                    |tbd. |
| smb                                           | tbd.                                    |tbd. |
| rsync --daemon                                | tbd.                                    |tbd. |