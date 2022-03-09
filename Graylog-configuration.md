### To set up Graylog:  
  
sudo yum install epel-release  
sudo yum install pwgen  

### Get java:  
  
sudo yum install java-<version_number>-openjdk-headless.x86_64  
  
  
### Set up MongoDB:
Create a new file at /etc/yum.repos.d/mongodb-org.repo  
[mongodb-org-4.2]  
name=MongoDB Repository  
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/  
gpgcheck=1  
enabled=1  
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc  
  
sudo yum install mongodb-org  
sudo systemctl daemon-reload  
sudo systemctl enable mongod.service  
sudo systemctl start mongod.service  
sudo systemctl --type=service --state=active | grep mongod  
  
### Install elasticsearch:  
rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch  

Create a new file at /etc/yum.repos.d/elasticsearch.repo
[elasticsearch-7.x]  
name=Elasticsearch repository for 7.x packages  
baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum  
gpgcheck=1  
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch  
enabled=1  
autorefresh=1  
type=rpm-md  
  
sudo yum install elasticsearch-oss  

Modify /etc/elasticsearch/elasticsearch.yml
sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT  
cluster.name: graylog  
action.auto_create_index: false  
EOT  
  
sudo systemctl daemon-reload  
sudo systemctl enable elasticsearch.service  
sudo systemctl restart elasticsearch.service  
sudo systemctl --type=service --state=active | grep elasticsearch  
  
  
### Install Graylog:  
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm  
sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins  


### Add configs:  
Inside of /etc/graylog/server/server.conf  
Add password_secret by using:  
pwgen -N 1 -s 96  
  
To set root_password_sha2:  
echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1  
  
http_bind_address=172.16.50.5:9000 (in this case)  
UNCOMMENT THIS LINE ^^^  
  
sudo systemctl daemon-reload  
sudo systemctl enable graylog-server.service  
sudo systemctl start graylog-server.service  
sudo systemctl --type=service --state=active | grep graylog  

sudo firewall-cmd --zone=public --permanent --add-port=514/tcp  
sudo firewall-cmd --reload  
  
LOG IN USING admin AND THE SET PASSWORD  
  
  
sudo firewall-cmd --zone=public --permanent --add-port=1514/tcp  
sudo firewall-cmd --reload  
  
change /etc/rsyslog.d/sec350.conf in web01 to include :1514 after IPs  
sudo systemctl restart rsyslog
  
### Some reflections:  
  
Had some difficulties with the installation documentation, a couple things being missing or not mentioned such as the default log-in or that the "action.auto_create_index: false" line for elasticsearch which you're supposed to uncomment isn't actually present, might be outdated. Also forgot to restart rsyslog once or twice, have to keep that in mind!

### 5.2 winlogbeat and sidecar configuration:  
  
Open up 5044/tcp for log01 to allow winlogbeat:  

sudo firewall-cmd --zone=public --permanent --add-port=5044/tcp  
sudo firewall-cmd --reload  
  
Sidecar:  
wget (github link for sidecar)  
./sidecar.exe /S -SERVERURL=http://log01-collinwestgate:9000/api -APITOKEN=yourapitoken  
cd 'C:\Program Files\Graylog\sidecar\'  
./graylog-sidecar.exe -service install  
./graylog-sidecar.exe -service start  
  
New winlogbeat collector configuration:  
\# Needed for Graylog  
fields_under_root: true  
fields.collector_node_id: ${sidecar.nodeName}  
fields.gl2_source_collector: ${sidecar.nodeId}  
  
output.logstash:  
   hosts: ["log01-collinwestgate:5044"]  
path:  
  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data  
  logs: C:\Program Files\Graylog\sidecar\logs  
tags:  
 \- windows  
winlogbeat:  
  event_logs:  
  
In collectors administration, check winlogbeat  
REMEMBER TO ADD IT WITH CONFIGURE!  