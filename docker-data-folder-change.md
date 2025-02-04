~~~bash
sudo systemctl stop docker.socket
sudo systemctl stop docker
sudo mkdir -p /home/sclab/docker-images/images
sudo vi /etc/docker/daemon.json
~~~

### daemon.json
~~~json
{
    "data-root": "/home/sclab/docker-images/images"
}
~~~

~~~bash
sudo systemctl start docker
~~~