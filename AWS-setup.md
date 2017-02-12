SSH into ec2
---

Your key must not be publicly viewable for SSH to work. Use this command if needed:
```
chmod 400 amb-bus-backend.pem
```

Connect to your instance using its Public DNS:
```
ssh -i amb-bus-backend.pem ec2-user@52.77.49.9
```


Install Docker
---

```
sudo yum install -y docker
sudo usermod -a -G docker ec2-user
sudo curl -L https://github.com/docker/compose/releases/download/1.4.0/docker-compose-`uname -s`-`uname -m` | sudo tee /usr/local/bin/docker-compose > /dev/null
sudo chmod +x /usr/local/bin/docker-compose
```

Install Maven
---

```
sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
sudo yum install -y apache-maven
mvn –version
```

Install Java 8
---
```
sudo yum install java-1.8.0
sudo yum install -y java-1.8.0-openjdk-devel
sudo yum remove java-1.7.0-openjdk

# set java 8 as default
sudo alternatives --config java
```

Switch to Java 8 in Maven
---
```
echo "JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.121-0.b13.29.amzn1.x86_64/" > ~/.mavenrc
```

Make the app run as a service
---
```
cd <app>/target
sudo chown ec2-user:ec2-user double-resource-0.0.1-SNAPSHOT.jar
sudo chmod 500 target/double-resource-0.0.1-SNAPSHOT.jar

# create a softlink using FULL path of jar file
sudo ln -s /home/ec2-user/amb-app/resource/target/double-resource-0.0.1-SNAPSHOT.jar /etc/init.d/double-resource-0.0.1-SNAPSHOT

# start service
sudo service double-resource-0.0.1-SNAPSHOT start
sudo service double-resource-0.0.1-SNAPSHOT status

# troubleshoot if it doesn't work
tail -f /var/log/double-resource-0.0.1-SNAPSHOT.log


```