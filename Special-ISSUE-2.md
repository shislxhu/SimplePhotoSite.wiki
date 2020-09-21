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