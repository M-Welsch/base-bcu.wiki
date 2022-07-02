# Vergleichstest zu Datenübertragungsraten

- NAS and BaSe are in the same LAN network
- Files:
  1. one 445MB file
  2. a bunch of files with 445MB in total (took a python environment)
- first testcase copies the files from one hdd to another while both are connected via USB3.0 to the NAS
- we use rsync to do the copy

| Testcase                                      | Transfer rate 445MB File | Transfer rate bunch |
|-----------------------------------------------|-----------------------------------------|--|
| local copy from one hdd to another (USB3.0) | ~45MB/s                                 |tbd. |
| iperf                                         | tbd.                                    |tbd. |
| sftp                                          | ~10MB/s                                 |tbd. |
| nfs                                           | tbd.                                    |tbd. |
| smb                                           | tbd.                                    |tbd. |
| rsync --daemon                                | tbd.                                    |tbd. |


With rsync command. `rsync -avh server:datasource/a_big_one/ sink_nfs --stats`: 6,05MB/s