# Welcome to the cacti-template wiki!

* All usernames/passwords are cacti/cacti ****except for the web UI, which is admin and Cactipw1!****
* Cacti interface is at http://host/cacti
* If you are having permissions issues with the RRD files, please run the upgrade script with 
`./cacti-upgrade.sh --fix-permissions`
* You can also disable 'Structured RRD Paths' in Configuration > Settings > Data > Data Location to avoid the RRD permissions issue.
* To backup your data at any time run the upgrade script with 
`./cacti-upgrade.sh --backup-data`
* To restore data from a previous Cacti backup run the upgrade script with
`./cacti-upgrade.sh --restore-data`
* If you are wanting a remote poller you MUST use a clean database upon install.
* Smokeping interface is at http://host/smokeping/smokeping.cgi

