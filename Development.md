# Tips and tricks to solve some issues
### Lost eos connection:
On the task node:
```
sudo -iu scoap3
/bin/k5start -K 30 -t -f /etc/scoap3ra.keytab -u scoap3ra@CERN.CH &
eosfusebind
ll /eos/project
```
### Running Scrapy on local files
In BASH

**FIXME: we need to fix problem with missing crawler_job.id in this file /opt/scoap3/lib/python2.7/site-packages/inspire_crawler/cli.py**
```
scoap3 crawler schedule Springer articles_upload --kwarg package_path=file:///eos/project/s/scoap3repo/BETA/harvesting/Springer/download/JHEP/ftp_PUB_18-11-21_08-01-20.zip
```

In scoap3 shell
```Python
from inspire_crawler.tasks import schedule_crawl 
schedule_crawl(workflow="articles_upload", spider="Springer", package_path="file:///eos/project/s/scoap3repo/BETA/harvesting/Springer/download/JHEP/ftp_PUB_18-11-21_08-01-20.zip",ftp_netrc="/opt/scoap3/var/scoap3-instance/harvesting_config/springer_netrc")
```
### Mount Elsevier harvest folder
```
sudo -iu scoap3
sshfs cern@ewiisftp.elsevier.com:/ftpdata/outputbuckets/CERN /mnt/elsevier-sftp/ -o uid=$(id -u scoap3) -p 22
```
Password in tbag.

# Harvesting docs
* APS: http://harvest.aps.org
* Elsevier: https://www.elsevier.com/authors/author-schemas/elsevier-xml-dtds-and-transport-schemas