~~~bash
sudo yum update -y
sudo yum install git -y

# amazon linux 2 or
sudo amazon-linux-extras install docker

# amazon linux 2023
sudo yum install -y docker

# start docker
sudo service docker start

# add ec2-user
sudo usermod -a -G docker ec2-user

# insatall docker-compose
sudo mkdir -p /usr/local/lib/docker/cli-plugins/
sudo curl -L https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
~~~