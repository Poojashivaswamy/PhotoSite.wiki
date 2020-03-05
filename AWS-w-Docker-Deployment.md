Section 1

Description:
This project is to first dockerize the Simple PhotoSite in Ruby on Rails use SQLite database and then deploy an dockerized rails application onto Amazon EC2 instance. The three step process is first we will deploy your Project into this Docker Container and check if the application works fine. Second process is to push the docker image to docker hub where in further it will be useful to fetch the docker image to Amazon EC2 instance. Final step is run a docker commands inside EC2 instance which. Steps are included in the following sections.

Youtube link: https://youtu.be/fvYJV2XEdXA

Steps of Dockerizing the rails application:
step1- Installing docker desktop on our local machine- Installs an application dosker.app and all packages of docker to our local machine.
step2 - Create an account in https://hub.docker.com/ - which we can push the docker images and can make it public viewable.
step3- check if the docker has installed using the $docker --version and $docker info

![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/docker%201.png)

step4- Inside the directory of our existing application, create a "dockerfile" and entrypoint.sh. These two file play a main role in building the environment to run my rails app by downloading all the dependencies for docker container. 

step 5- Run a docker which build docker image. $sudo docker build . -t <image_tag_name>
(Screen of this build docker is two page terminal output, because it shows all the dependencies have been downloaded  and run.
Docker image will be build and can be viewed by giving $docker images. 
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/docker%20images.png)

step 6 - After successfully creating docker image, docker container is created and can be viewed with this command. $sudo docker ps -a (gives the list and information of all the containers created)

step 7 - $ docker container run -d <image id> 
We need to run a container with image id. Because Docker containers encapsulate everything an application needs to run, it allow applications to run on this docker host.

step 8- To run our application. 
docker run -p 3000:3000 <image id>
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/docker%20final%20step.png)

set 9- create a repository in docker hub, and then push the docker image to docker hub repository.
$ docker push <respository_name>/<image name>:latest
Where this docker image will be pulled to EC2 instance from docker hub.

Section 2- Demonstration of application launching n working
# 1. Launch instance
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/launch_instance.png)

# 2.1.select latest "Ubuntu Server 18.04 LTS (HVM)"
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/step1.png)
# 2.2. Choose an Instance Type as General purpose t2.micro Free tier eligible.

# 2.3. Configure default Instance Details

# 2.4.Add Storage - click next to choose default 

# 2.5. click next

# 2.6. Configure Security Group -  select custom TCP rule, port range as "0-3000" & source as 0.0.0.0/0. 
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/security_group.png)

# 2.7. click launch and generate keypair and download. PFB screenshot for reference.
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/keypair.png)


# 3. Created 2 instances by following above step 2.
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/instacnes%20running.png)

# 4.select the instance you want to connect and follow the steps defined in pop-up window . copy/paste the ssh Example:
# ssh -i "poojakey1.pem" ubuntu@ec2-35-172-142-4.compute-1.amazonaws.com
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/connect%20your%20instance.png)
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/ssh%20into%20instance%20using%20dns.png)


# 5. docker login --username poojakarthik --password-stdin < ./password

# 6.docker pull poojakarthik/photo
## ref: https://hub.docker.com/repository/docker/poojakarthik/photo

# 7.docker run -p 3000:3000 poojakarthik/photo
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/docker%20run.png)

8.accessing the page from my machine browser using the IP address of EC2.
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/ec2finalrunningapp.png)
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/ec2runningfianl2.png)

Section 3- Implemented all the required steps and application on EC2 is deployed successfully. No error at this time.
Section 4 - Youtube URL- https://youtu.be/fvYJV2XEdXA

Section 5- SPECIAL ISSUE 1 You must SOLVE---what happens when an instance stops running
 ## 1. go to S3
## 2. create a bucket by giving your custom readable name.
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/create%20bucket.png)

## 3. To export your instance, use the create-instance-export-task command.
## a. get an instance id from instances
## execute the below command.

aws ec2 create-instance-export-task --description "RHEL5 instance" --instance-id i-0a4a46a00a811e9a2 --target-environment vmware --export-to-s3-task DiskImageFormat=vmdk,ContainerFormat=ova,S3Bucket=my-photosite-bucket,S3Prefix=RHEL5


Section 6- SPECIAL ISSUE 2 SOLVE---what happens when reboot instance& what can you do?
--> every time when reboot happens. a new DNS name/IP address gets generated. In such case, the **Elastic IP** will be used to login into the EC2 instance and access. 

### a.Steps to create Elastic IP:

### b.once you create an Elastic IP address associate it to instance as shown below
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/associate%20IP%20address.png)

![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/elastic%20ip%20address.png)
### c.login using Elastic IP address instead of public DNS as shown before.
ssh -i "poojakey1.pem" ubuntu@35.172.142.4
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/ssh%20using%20elstic%20ip%20address.png)

### d.we can also access the webpage using elastic IP address.
![](https://github.com/Poojashivaswamy/PhotoSite/blob/master/tmp/access%20using%20elastic%20ip%20address.png)
