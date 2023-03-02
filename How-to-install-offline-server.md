# 1. install docker
~~~bash
# centos link
https://docs.docker.com/engine/install/centos/#install-from-a-package

# require rpm
containerd.io-1.6.9-3.1.el7.x86_64.rpm        docker-ce-cli-23.0.1-1.el7.x86_64.rpm              docker-scan-plugin-0.9.0-3.el7.x86_64.rpm
docker-buildx-plugin-0.10.2-1.el7.x86_64.rpm  docker-ce-rootless-extras-23.0.1-1.el7.x86_64.rpm
docker-ce-23.0.1-1.el7.x86_64.rpm             docker-compose-plugin-2.6.0-3.el7.x86_64.rpm

# install rpm
yum install ./*.rpm
or
rpm -Uvh --nodeps *.rpm

# start
sudo systemctl start docker
~~~

# 2. download this repository files as a zip file.
https://github.com/sclab-io/docker-images/archive/refs/heads/main.zip

# 3. upload zip file to the server.

# 4. unzip
~~~bash
unzip docker-images-main.zip
~~~

# 5. make SCLAB Studio image file
## 5.1. install docker in your computer
https://docs.docker.com/engine/install/

## 5.2. download sclab images [in your computer]
~~~bash
docker pull mongo:4.4 
docker pull bytemark/smtp
docker pull bitnami/redis:7.0.9
docker pull sclabio/webapp:1.0.0
docker pull sclabio/gis-process:1.0.0
docker pull sclabio/mqtt-client:1.0.0
docker pull sclabio/mqtt-broker:1.0.0
docker pull sclabio/kafka-client:1.0.0
~~~

## 5.3. convert image to tar [in your computer]
~~~bash
docker save -o mongo.tar mongo:4.4
docker save -o smtp.tar bytemark/smtp
docker save -o redis.tar bitnami/redis:7.0.9
docker save -o webapp.tar sclabio/webapp:1.0.0
docker save -o gis-process.tar sclabio/gis-process:1.0.0
docker save -o mqtt-client.tar sclabio/mqtt-client:1.0.0
docker save -o mqtt-broker.tar sclabio/mqtt-broker:1.0.0
docker save -o kafka-client.tar sclabio/kafka-client:1.0.0
~~~ 

## 5.4. upload tar file to the server

## 5.5. convert tar file to image [in offline server]
~~~bash
docker load -i mongo.tar
docker load -i smtp.tar
docker load -i redis.tar
docker load -i webapp.tar
docker load -i gis-process.tar
docker load -i mqtt-client.tar
docker load -i mqtt-broker.tar
docker load -i kafka-client.tar
~~~

## 5.6. continue install
https://github.com/sclab-io/docker-images/blob/main/README.md#step-3-modify-config-files-from-this-source


