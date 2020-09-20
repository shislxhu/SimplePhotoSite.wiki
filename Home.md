# Using docker deploy Ror to AWS EC2 instance

## Introduction

Simple PhotoSite based on Ruby on Rails,using Docker Container to deploy to an EC2(AWS) instance. 

Here are the public DNS which is connected to website:

1.

[http://ec2-54-237-166-237.compute-1.amazonaws.com:3000/user/index](http://ec2-54-237-166-237.compute-1.amazonaws.com:3000/user/index)

[http://ec2-54-237-166-237.compute-1.amazonaws.com:3000/photo/index?id=1](http://ec2-54-237-166-237.compute-1.amazonaws.com:3000/photo/index?id=1)

2.

[http://54.237.166.237:3000/user/index](http://54.237.166.237:3000/user/index)

[http://54.237.166.237:3000/photo/index?id=1](http://54.237.166.237:3000/photo/index?id=1)

### Instance Setup

[How to create EC2 configured instance  (Youtube)](https://www.youtube.com/watch?v=9Dnt8iDho-Y)

### Start of Docker

After creating an EC2 instance, need to pull docker image of Ruby. Go to [ruby-Docker Hub](https://hub.docker.com/_/ruby) , select the version we need and copy command. Write a Dockerfile based on this image and project. Upload this project including Dockerfile to the server we created before. Then on the server, build and run docker.



## Application Setup

### Connect server

`ssh -i "SHIXIN.pem" ubuntu@ec2-54-160-203-157.compute-1.amazonaws.com`

![截屏2020-09-18 下午5.32.36](https://tva1.sinaimg.cn/large/007S8ZIlgy1givntab891j31q00u0aq9.jpg)

### Configure Docker

After you connect to ubuntu server, then pull the ruby basic image based on your application ruby version from Docker Hub. In this project, choose ruby 2.6.

`sudo docker pull ruby:2.6`

![111600409831_.pic_hd](https://tva1.sinaimg.cn/large/007S8ZIlgy1givo36c7mjj311w0qik2x.jpg)

use `docker -v` to check if it has installed correctly.

### Upload Project

Upload project to server.

Create a file on server:

`mkdir /home/upload`

Modify authority of this file, make it allow to be written:

`sudo chmod 0777 /home/upload`

![截屏2020-09-18 下午5.48.15](https://tva1.sinaimg.cn/large/007S8ZIlgy1givo7dzytwj316k0pmtl1.jpg)

Upload project file from local to server:

`ssh -i "pem" PhotoSite.zip ubuntu@ec2-54-160-203-157.compute-1.amazonaws.com:/home/upload  `

![截屏2020-09-18 上午12.50.48](https://tva1.sinaimg.cn/large/007S8ZIlgy1givoc9gq9fj311w0qi49z.jpg)

Then unzip this file (if unzip command not found, please install it first):

![image-20200918175451381](https://tva1.sinaimg.cn/large/007S8ZIlgy1givody01vhj310c0je79y.jpg)

Unzip successfully:

![image-20200918175659228](https://tva1.sinaimg.cn/large/007S8ZIlgy1givog5phwdj310c0jewk8.jpg)

### Docker Setup

Use `docker build` to create image through Dockerfile:

`docker build -t rb .`

![image-20200918180212456](https://tva1.sinaimg.cn/large/007S8ZIlgy1givolkoe0dj310c0mi79o.jpg)

After it , run the docker:

`docker run --name rb -p 3000:3000 -d rb:latest`

![image-20200918180327703](https://tva1.sinaimg.cn/large/007S8ZIlgy1givomvvsgbj310c0mi79y.jpg)

Get into the container to start program (This operation is similar with operation in virtual) :

`docker run --name rb001 -p 3000:3000 -it rb:latest /bin/bash`

![image-20200918180548068](https://tva1.sinaimg.cn/large/007S8ZIlgy1givopbqzj7j310c0mijw3.jpg)

 Start the project:

`rails server -b 0.0.0.0 -p 3000 -e development`  

Then it shows yarn is out of date, need to install package:

`apt-get update && sudo apt-get install --no-install-recommends yarn`

`apt-get install --no-install-recommends yarn`

`yarn install --check-files`

Add the above commands to Dockerfile, rebuild and rerun docker.

![image-20200918214938291](https://tva1.sinaimg.cn/large/007S8ZIlgy1givv686k0rj31ej0u015c.jpg)

Go to fix the Blocked Host problem as needed, since Rails 6 has a new feature where only whitelisted hosts are allowed to be accessed. 

1.Change directory to PhotoSite/configure/environments

2.Edit development.rb file

3.Add a command line “config.hosts.clear” to clear the entire whitelist to fix the problem

Check if docker works:

`docker ps`

![image-20200918215102506](https://tva1.sinaimg.cn/large/007S8ZIlgy1givv7pvh9gj31qs0tiwrk.jpg)

Docker rb is running successfully.

Check logs of docker rb:

`docker logs rb`

![image-20200918215240024](https://tva1.sinaimg.cn/large/007S8ZIlgy1givv9dmnnaj30rs07kta6.jpg)

As it shows , server runs successfully. 

Enter the url to access to website.

[http://ec2-54-237-166-237.compute-1.amazonaws.com:3000/](http://ec2-54-237-166-237.compute-1.amazonaws.com:3000/)

## **Useage inside the Amazon AWS console**

![截屏2020-09-19 下午7.18.46](https://tva1.sinaimg.cn/large/007S8ZIlgy1giwwio5n4ej31im0u016i.jpg)



## Discussion of anything NOT working

When I deploy my application to docker container on Ubuntu server. At first when I run my docker and I use `docker ps`  to check docker details and status. Nothing shows. Then I use `docker run /bin/bash ` to try to start the application munually.  This command is to go into the container. I use `rails server -b 0.0.0.0 -p 3000` to start ruby application. And it shows yarn package is out of date and I need to update the yarn package. I go back to Dockerfile and add :

`RUN apt-get install --no-install-recommends yarn`

`RUN yarn install --check-files`

![截屏2020-09-19 下午10.44.57](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix2e9wq5jj30kw052t9d.jpg)

At first, I add these two lines under RUN gem install bundler -v '2.0.2' . Build docker and error occurs. Then I try to append them after `EXPOSE 3000`. Build it again. This time it builds successfully and runs successfully.

![截屏2020-09-19 下午10.46.32](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix2g553brj30p80ck3zh.jpg)

Another one is I refer to the Dockerfile from [sample rails app of Jetbrains](https://github.com/JetBrains/sample_rails_app/blob/master/Dockerfile) and there its `#CMD ["rails", "server", "-b", "0.0.0.0"]`  is commented. So I can't start the app through docker successfully. Finally I double checked Dockerfile,  found this problem and solved it.



## Youtube video

[setup of EC2 instance with Ruby on Rails](https://www.youtube.com/watch?v=Z4RLrznK4LM)

[Setup of EC2 instance with docker of ruby](https://www.youtube.com/watch?v=j0xbVnojId8)

[Setup of EC2 instance with PhotoSite files on S3](https://www.youtube.com/watch?v=GKb2Gm7ises)

[show AWS console where deploy EC2 instance](https://www.youtube.com/watch?v=Nrypnh3_XA8)

[show in browser bringing up PhotoSite 2 urls now deployed on AWS and working](https://www.youtube.com/watch?v=3TgrviOwjPk)



## **Special Issue 1: What happens when an instance stops running**

If we stop instances, the data on the ephemeral storage of our instances will be lost. Therefore,  we need to save our instance in Amazon S3 as an AMI to avoid been lost when we stop the instance. So we can us AMI to lauch our runnable instance as needed.

Freeze the instance:

1.Create image

![截屏2020-09-19 下午9.55.02](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix17ntkutj31or0u0k68.jpg)

2.Check our AMIs and Snapshots if create image successfully:

![截屏2020-09-19 下午10.03.13](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix18j6aduj31ks0u0amo.jpg)

![截屏2020-09-19 下午10.03.33](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix18midzgj31kp0u0n9n.jpg)

## **Special Issue 2: What happens when reboot instance & what can we do?**

If we reboot instance, the IP address will change. We need to create an Elastic IP and associate it to the instance. Then we will get a fixed IP.

Create an Elastic IP:

![截屏2020-09-19 下午10.10.09](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix1ss3w4xj31qs0kataw.jpg)

![截屏2020-09-19 下午10.10.30](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix1tpxjolj31us0oa42p.jpg)

Associate address:

![截屏2020-09-19 下午10.10.48](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix1uvoip4j31qk0cun0i.jpg)

![截屏2020-09-19 下午10.11.33](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix1vap394j311q0u0grn.jpg)

Check sucees or not:

![截屏2020-09-19 下午10.27.49](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix1wg0om5j31jr0u0awv.jpg)

Success.

## DISCUSS EC2 (Amazon's IaaS option) for our RoR project versus using ElasticBeanstalk (Amazon's PaaS opton)

Both of them can help us deploy our application to the server. But they are different.

EC2 is Amazon service that allows us to create server. We pay by the hour and we can stop it any time. On EC2 , we can configure kinds of environments by ourselves. 

Elastic Beanstalk is one layer of abstraction away from the EC2 layer. Elastic Beanstalk will setup an "environment" for us that can contain a number of EC2 instances. Developers can just simply upload their application, and Elastic Beanstalk will handle the implement automatically. We can use Elastic Beanstalk when we need to focus on the website and reduce some system operations.