## **Special Issue 1: What happens when an instance stops running**

If we stop instances, the data on the ephemeral storage of our instances will be lost. Therefore,  we need to save our instance in Amazon S3 as an AMI to avoid been lost when we stop the instance. So we can us AMI to lauch our runnable instance as needed.

Freeze the instance:

1.Create image

![截屏2020-09-19 下午9.55.02](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix17ntkutj31or0u0k68.jpg)

2.Check our AMIs and Snapshots if create image successfully:

![截屏2020-09-19 下午10.03.13](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix18j6aduj31ks0u0amo.jpg)

![截屏2020-09-19 下午10.03.33](https://tva1.sinaimg.cn/large/007S8ZIlgy1gix18midzgj31kp0u0n9n.jpg)