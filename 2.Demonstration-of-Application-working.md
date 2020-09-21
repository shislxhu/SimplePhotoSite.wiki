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
