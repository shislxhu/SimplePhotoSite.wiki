## Discussion of anything NOT working

When I deploy my application to docker container on Ubuntu server. At first when I run my docker and I use `docker ps`  to check docker details and status. Nothing shows. Then I use `docker run /bin/bash ` to try to start the application munually.  This command is to go into the container. I use `rails server -b 0.0.0.0 -p 3000` to start ruby application. And it shows yarn package is out of date and I need to update the yarn package. I go back to Dockerfile and add :

`RUN apt-get install --no-install-recommends yarn`

`RUN yarn install --check-files`

![截屏2020-09-19 下午10.44.57](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix2e9wq5jj30kw052t9d.jpg)

At first, I add these two lines under RUN gem install bundler -v '2.0.2' . Build docker and error occurs. Then I try to append them after `EXPOSE 3000`. Build it again. This time it builds successfully and runs successfully.

![截屏2020-09-19 下午10.46.32](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix2g553brj30p80ck3zh.jpg)

Another one is I refer to the Dockerfile from [sample rails app of Jetbrains](https://github.com/JetBrains/sample_rails_app/blob/master/Dockerfile) and there its `#CMD ["rails", "server", "-b", "0.0.0.0"]`  is commented. So I can't start the app through docker successfully. Finally I double checked Dockerfile,  found this problem and solved it.

