# Graylog + Container + Ubuntu

[TOC]

## install Ubuntu 22.04

1. start install ubuntu
![fig1](images/install_ubuntu_1.png)
2. select minimal installation
![fig2](images/install_ubuntu_2.png)
3. installation iwth LVM
![fig3](images/install_ubuntu_3.png)
4. select time zone (taipei)
5. Enter Computer name and account
![fig4](images/install_ubuntu_4.png)

## Setup Ubuntu 

### network
All Application > Settings > Wired
![fig5](images/install_ubuntu_5.png)

### Repository 

```
$ vi /etc/apt/source.lst
deb http://tw.archive.ubuntu.com/ubuntu/ jammy main restricted
deb http://tw.archive.ubuntu.com/ubuntu/ jammy-updates main restricted
deb http://tw.archive.ubuntu.com/ubuntu/ jammy universe
deb-src http://tw.archive.ubuntu.com/ubuntu/ jammy universe
deb http://tw.archive.ubuntu.com/ubuntu/ jammy-updates universe
$ vi /etc/apt/apt.conf
Acquire::http::Proxy "http://10.14.25.128:8080";
```
> apply proxy server "tpemispr01" ACL
### ssh
```
$ apt update
$ sudo apt update
$ sudo apt install openssh-server

$ ufw disable
$ sudo systemctl status ssh
```

### snmp
```
$ sudo apt install snmpd
$ sudo vim /etc/snmp/snmpd.conf
# agentaddress  127.0.0.1,[::1]
agentAddress  udp:161,udp6:[::1]:161

# view   systemonly  included   .1.3.6.1.2.1.1
# view   systemonly  included   .1.3.6.1.2.1.25.1
view   all  included   .1

#rocommunity  public default -V systemonly
#rocommunity6 public default -V systemonly
rocommunity winfoundry
```
### time server

```diff
$ sudo apt-get install ntp
$ sudo vim /etc/ntp.conf
+ server 192.168.21.12
```

### Antivirus
```diff
$ dpkg -i Agent-Core-Ubuntu_22.04-20.0.0-7719.x86_64.deb
```
> ASK SN'teams to check status on antivirus console 

### join domain
```
$ sudo hostnamectl set-hostname tpedbslog91.winfoundry.com
$ sudo apt install sssd-ad sssd-tools realmd adcli

$ sudo realm -v discover winfoundry.com
 * Resolving: _ldap._tcp.winfoundry.com
 * Performing LDAP DSE lookup on: 192.168.1.11
 * Performing LDAP DSE lookup on: 10.14.25.2
 * Successfully discovered: winfoundry.com
winfoundry.com
  type: kerberos
  realm-name: WINFOUNDRY.COM
  domain-name: winfoundry.com
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: sssd-tools
  required-package: sssd
  required-package: libnss-sss
  required-package: libpam-sss
  required-package: adcli
  required-package: samba-common-bin

$ sudo realm join -U adm47 winfoundry.com
```
## Setup Graylog using docker

### Setup dedicated filesystem for graylog

```
$ fdisk /dev/sdb
Disk /dev/sdb: 200 GiB, 214748364800 bytes, 419430400 sectors
Disk model: Virtual disk
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0xbe45419c

Device     Boot Start       End   Sectors  Size Id Type
/dev/sdb1        2048 419430399 419428352  200G 8e Linux LVM

$ pvcreate /dev/sdb1

$ vgcreate vg_graylog /dev/sdb1
$ mkdir /graylog
$ lvcreate -L 199G -n graylog vg_graylog
  Logical volume "graylog" created.
$ mkfs.ext4 /dev/mapper/vg_graylog-graylog
$ vi /etc/fstab 
/dev/mapper/vg_graylog-graylog /graylog          ext4    defaults       0       0
$ mount -a
$ chmod -R 777 /graylog
```

### Install Docker
```
$ cd ~/software
$ ls *.deb
Agent-Core-Ubuntu_22.04-20.0.0-7719.x86_64.deb
containerd.io_1.6.22-1_amd64.deb
docker-buildx-plugin_0.11.2-1~ubuntu.22.04~jammy_amd64.deb
docker-ce_24.0.6-1~ubuntu.22.04~jammy_amd64.deb
docker-ce-cli_24.0.6-1~ubuntu.22.04~jammy_amd64.deb
docker-ce-rootless-extras_24.0.6-1~ubuntu.22.04~jammy_amd64.deb
docker-compose-plugin_2.21.0-1~ubuntu.22.04~jammy_amd64.deb
$ sudo dpkg -i *.deb
```

### Launch Graylog Server
```bash
$ sudo docker load -i graylog-5-1-2.tar
$ sudo docker load -i mongo-6-0-9.tar
$ sudo docker load -i elasticsearch-7-17-2.tar
$ sudo docker load -i nginx.tar
$ cd /graylog/
$ vi docker-compose.yml
version: '3'
services:
  # MongoDB: https://hub.docker.com/_/mongo/
  mongo:
    image: mongo:6.0.9
    container_name: Graylog_Mongo
    environment:
      - "TZ=Asia/Taipei"
    volumes:
      - /graylog/mongo_data:/data/db
    networks:
      - graylog

  # Elasticsearch: https://www.elastic.co/guide/en/elasticsearch/reference/7.10/docker.html
  elasticsearch:
    image: elasticsearch:7.17.2
    container_name: Graylog_ES
    environment:
      - discovery.type=single-node
      - http.host=0.0.0.0
      - transport.host=localhost
      - network.host=0.0.0.0
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Dlog4j2.formatMsgNoLookups=true -Xms512m -Xmx512m"
      - "TZ=Asia/Taipei"
    volumes:
      - /graylog/es_data:/usr/share/elasticsearch/data
    ulimits:
      memlock:
        soft: -1
        hard: -1
    #deploy:
      #resources:
        #limits:
          #memory: 1g
    networks:
      - graylog

  graylog:
    image: graylog/graylog:5.1.2
    container_name: Graylog_Server
    hostname: tpedbslog91
    environment:
      # CHANGE ME (must be at least 16 characters)!
      - GRAYLOG_PASSWORD_SECRET=somepasswordpepper
      - GRAYLOG_MESSAGE_JOURNAL_MAX_SIZE=150GB
      # Password: admin
      # - GRAYLOG_ROOT_USERNAME=admin
      # - GRAYLOG_ROOT_PASSWORD_SHA2=8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918
      - GRAYLOG_ROOT_TIMEZONE=Asia/Taipei
      - GRAYLOG_TIMEZONE=Asia/Taipei
      - "TZ=Asia/Taipei"
        #      - GRAYLOG_HTTP_BIND_ADDRESS=127.0.0.1:9000
      - GRAYLOG_HTTP_BIND_ADDRESS=0.0.0.0:9000
      - GRAYLOG_TRANSPORT_EMAIL_ENABLED= true
      - GRAYLOG_TRANSPORT_EMAIL_HOSTNAME= 192.168.21.75
      - GRAYLOG_TRANSPORT_PROTOCOL= smtp
      - GRAYLOG_TRANSPORT_EMAIL_PORT= 25
      - GRAYLOG_TRANSPORT_EMAIL_USE_AUTH= false
      - GRAYLOG_TRANSPORT_EMAIL_USE_TLS= false
      - GRAYLOG_TRANSPORT_EMAIL_USE_SSL= false
    entrypoint: /usr/bin/tini -- wait-for-it elasticsearch:9200 --  /docker-entrypoint.sh
    volumes:
      - /graylog/graylog_data/journal:/usr/share/graylog/data/journal
      - /graylog/graylog_data/plugin:/usr/share/graylog/plugin
      - /graylog/graylog_data/contentpacks:/usr/share/graylog/data/contentpacks
      - /etc/cer/:/etc/cer/
    networks:
      - graylog
    restart: always
    depends_on:
      - mongo
      - elasticsearch
    ports:
      # Graylog web interface and REST API
      # - 9000:9000
      # Syslog TCP
      - 1514:1514
      # Syslog UDP
      - 1514:1514/udp
      # GELF TCP
      - 12201:12201
      # GELF UDP
      - 12201:12201/udp
      - 5044:5044

  nginx:
    image: nginx:latest
    container_name: Graylog_proxy
    volumes:
      - /graylog/nginx/conf.d:/etc/nginx/conf.d
      - /graylog/nginx/ssl:/etc/nginx/ssl
    ports:
      - 80:80
      - 443:443
    networks:
      - graylog
    restart: always

networks:
  graylog:
    driver: bridge


$ chmod -R 755 /graylog

```


### Setup Graylog Server to HTTPS
1. install nginx
```
$ sudo apt install nginx
$ mkdir /etc/nginx/ssl
```

2. Create Self-Certificate CA
```
$ cd /graylog
$ mkdir ssl;cd ssl
$ vi ssl.conf
[req]
prompt = no
distinguished_name = req_dn
req_extensions = req_ext
[req_dn]
C = TW
ST = Taiwan
L = Taipei
O = Win Semiconductors Corp.
OU = IT
CN = tpedbslog91.winfoundry.com
[req_ext]
subjectAltName = @alt_names
[alt_names]
DNS.1 = tpedbslog91.winfoundry.com
IP.1 = 10.18.2.91
$ openssl req -new -nodes -sha256 -utf8 -newkey rsa:2048 -keyout server.key -out server.csr -config ssl.conf

```
3. Get CA from (AD CS)WIN-root

- Copy contents of CSR `cat server.csr` to clipboard
- Paste the content to [CA Server](https://tpemisca02.winfoundry.com/certsrv/)
- After CA admin's release CA , download CER and copy to server

4. Config nginx reverse proxy & HTTPS

- put ca files to nginx's dir
```
$ cp server.key /etc/nginx/ssl/
$ cp certnew.cer /etc/nginx/ssl/server.csr
```
> file **certnew.cer** is download from ca server

- edit config
```
$  vi /graylog/nginx/conf.d/graylog.conf
server {
    listen        443 ssl http2;
    server_name   tpedbslog91.winfoundry.com;
    ssl_certificate "/etc/nginx/ssl/server.csr";
    ssl_certificate_key "/etc/nginx/ssl/server.key";
    ssl_session_cache shared:SSL:1m;
    ssl_session_timeout  2m;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_protocols  TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    location / {
        proxy_pass       http://graylog:9000;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Graylog-Server-URL https://$server_name/;
    }
}


```
5. Start Service

```
$ sudo docker compose  up -d

```

