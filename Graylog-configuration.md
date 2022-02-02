### To set up Graylog:  
  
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
  
  

