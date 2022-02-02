### Install Graylog + Dependencies:
Source: `https://docs.graylog.org/docs/centos`
***


Java: `sudo yum install java-11-openjdk-headless`

MongoDB: 
Add to `/etc/yum.repos.d/mongodb-org.repo`
```[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
```

Install: `sudo yum install mongodb-org`

```sudo systemctl daemon-reload
sudo systemctl enable mongod.service
sudo systemctl start mongod.service
sudo systemctl --type=service --state=active | grep mongod
```
ElasticSearch:

`rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch`

Add to `/etc/yum.repos.d/elasticsearch.repo`

```
[elasticsearch-7.x]
name=Elasticsearch repository for 7.x packages
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```
`sudo yum install elasticsearch-oss` - Install

Modify config file: 
```
sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
cluster.name: graylog
action.auto_create_index: false
EOT
```

```
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl restart elasticsearch.service
sudo systemctl --type=service --state=active | grep elasticsearch
```

Graylog:

Install:
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins
```

Modify config:

> Read the instructions within the configurations file and edit as needed, located at /etc/graylog/server/server.conf. Additionally add password_secret and root_password_sha2 as these are mandatory and Graylog will not start without them.

Create root_password_sha2: `echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1`

> To be able to connect to Graylog you should set http_bind_address to the public host name or a public IP address of the machine you can connect to.

```
sudo systemctl daemon-reload
sudo systemctl enable graylog-server.service
sudo systemctl start graylog-server.service
sudo systemctl --type=service --state=active | grep graylog
```


Notes:

Use: `java-11-openjdk-headless`

Do: `http_bind_address=172.16.50.5:9000` (we will change this when we relocate log01)

`Add a firewall rule for 9000/tcp`

Change client config to point to ports used: (web01 -> 1514)
