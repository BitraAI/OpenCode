$ curl -O https://download.onlyoffice.com/apps/apps-install.sh
$ chmod +x apps-install.sh
$ sudo ./apps-install.sh docker

The following NEW packages will be installed:
  net-tools
0 upgraded, 1 newly installed, 0 to remove and 237 not upgraded.
Need to get 207 kB of archives.
After this operation, 1,229 kB of additional disk space will be used.
Get:1 http://ports.ubuntu.com/ubuntu-ports noble-updates/main arm64 net-tools arm64 2.10-0.1ubuntu4.4 [207 kB]
Fetched 207 kB in 0s (971 kB/s)
Selecting previously unselected package net-tools.
(Reading database… 542109 files and directories currently installed.)
Preparing to unpack …/net-tools_2.10-0.1ubuntu4.4_arm64.deb…
Unpacking net-tools (2.10-0.1ubuntu4.4)…
Setting up net-tools (2.10-0.1ubuntu4.4)…
Processing triggers for man-db (2.12.0-4build2)…
Scanning processes...                                                                               
Scanning candidates...                                                                              
Scanning processor microcode...                                                                     
Scanning linux images...                                                                            

Running kernel seems to be up-to-date.

The processor microcode seems to be up-to-date.

Restarting services...

Service restarts being deferred:
 systemctl restart NetworkManager.service
 systemctl restart bluetooth.service
 /etc/needrestart/restart.d/dbus.service
 systemctl restart wpa_supplicant.service

No containers need to be restarted.

User sessions running outdated binaries:
 user @ session #601: opencode[1241753]
 user @ user manager service: systemd[2306]

No VM guests are running outdated hypervisor (qemu) binaries on this host.
67bd76e1472a1e5794d6ecae3c7d3fa445d9aba098c1e2a3f1e0659c7ef00c70
Downloading configuration files to /app/onlyoffice...OK
[+] up 70/70
 ✔ Image mysql:8.3.0                        Pulled                                             13.3s
 ✔ Image onlyoffice/documentserver:10.0.0.1 Pulled                                              0.2s
 ✔ Image onlyoffice/opensearch:3.5.0        Pulled                                             19.5s
 ✔ Image onlyoffice/apps:4.0.2.1            Pulled                                             25.9s
 ✔ Volume onlyoffice_ds_postgresql          Created                                             0.0s
 ✔ Volume onlyoffice_webroot_path           Created                                             0.0s
 ✔ Volume onlyoffice_mysql_data             Created                                             0.0s
 ✔ Volume onlyoffice_os_data                Created                                             0.0s
 ✔ Volume onlyoffice_ds_fonts               Created                                             0.0s
 ✔ Volume onlyoffice_ds_state               Created                                             0.0s
 ✔ Container onlyoffice-opensearch          Started                                             0.8s
 ✔ Container onlyoffice-document-server     Started                                             0.9s
 ✔ Container onlyoffice-mysql-server        Started                                             0.8s
 ✔ Container onlyoffice-apps                Started                                             0.9s

Thank you for installing ONLYOFFICE Apps.

$ docker ps | grep onlyoffice
32509cec6e97   onlyoffice/apps:4.0.2.1                           "/docker-entrypoint.…"   26 seconds ago   Up 24 seconds (health: starting)   0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp, 5050/tcp   onlyoffice-apps
5cd8ecbd023b   mysql:8.3.0                                       "docker-entrypoint.s…"   26 seconds ago   Up 24 seconds (healthy)            3306/tcp, 33060/tcp                               onlyoffice-mysql-server
bbc028a09373   onlyoffice/documentserver:10.0.0.1                "/app/ds/run-documen…"   26 seconds ago   Up 24 seconds (healthy)            80/tcp, 443/tcp                               onlyoffice-document-server
d8cd889e1bbc   onlyoffice/opensearch:3.5.0                       "./opensearch-docker…"   26 seconds ago   Up 24 seconds (healthy)            9300/tcp, 9600/tcp, 127.0.0.1:9200->9200/tcp, 9650/tcp                               onlyoffice-opensearch
