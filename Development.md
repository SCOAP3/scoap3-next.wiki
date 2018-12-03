# Tips and tricks to solve some issues
### Lost eos connection:
On the task node:
```
sudo -iu scoap3
/bin/k5start -K 30 -t -f /etc/scoap3ra.keytab -u scoap3ra@CERN.CH &
eosfusebind
ll /eos/project
```
