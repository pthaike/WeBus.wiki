#WeBus客户端运行实例 ![logo](https://github.com/pthaike/WeBus/blob/master/imgs/webus_small.png)
## 功能

>+ 地图路线查询：公交查询，驾车查询，步行查询，用的是百度地图
>+ 公交路线拥挤情况，包括车上人的拥挤和公交路线的拥挤
>+ 信息通告
>+ 用户评论
>+ 灾害天气提醒
>+ 用户信息，绑定交通卡

##首页
![User Interface](https://github.com/pthaike/WeBus/blob/master/imgs/1.png)
##用户界面
![User Interface](https://github.com/pthaike/WeBus/blob/master/imgs/2.jpg)
![User Interface](https://github.com/pthaike/WeBus/blob/master/imgs/3.jpg)

如上图所示，根据上海的国际大都市的环境，我们提供了两种语言的环境，可以通过右上角的的按钮进行语言切换

###路线查询
**公交路线查询**

![Drive Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/4.jpg)

**步行路线查询**

![Bus Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/6.jpg)

**驾车路线查询**

![Walk Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/5.jpg)

**地图路线显示**

![Drive Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/7.jpg)


上面前三个图是对一个地点进行查询的公交，步行和驾车路线图，第四个图是点击地图上的按钮就可以在地图上显示每一步需要怎么走，不像传统的地图只是用列表显示每条路线的方案

###拥堵查询
![Crowd Serach](https://github.com/pthaike/WeBus/blob/master/imgs/8.jpg)

其中左边为查询公交路线的站点情况，右边为每趟公交路线每天从6点到24点的公交车上人数拥堵情况，我们系统对一周的各天情况给出不同的拥堵情况，为用户提供实时的信息来安排出行

###信息公告
![Crowd Serach](https://github.com/pthaike/WeBus/blob/master/imgs/9.jpg)

为公交调度部门提供接口来进行信息发布，用户可以浏览信息得到公交的调整情况

###用户评论
![Crowd Serach](https://github.com/pthaike/WeBus/blob/master/imgs/10.jpg)

这是重要的组成部分，用户可以浏览评论信息，并且对公交路线进行评论，包括公交路线的拥堵情况和车上人流量的拥堵情况，这些信息可以反馈给公交调度部门，实时地调整公交运行。并且这些信息也是我们进行建模的特征，分析拥堵情况的一个重要因素

###灾害天气提醒
![Crowd Serach](https://github.com/pthaike/WeBus/blob/master/imgs/11.jpg)

服务器从Yahoo API获取实时的天气情况，如果是糟糕的天气，如暴风雨或者大风，像用户提供以往容易发生交通事故的地段，从而让用户合理安排自己的出行

###用户信息
![User Info](https://github.com/pthaike/WeBus/blob/master/imgs/12.jpg)

我们为用户提供了一个信息管理界面，用户可以绑定自己的公交卡，查询公交卡的消费情况和剩余金额

###用户注册登录
![User Info](https://github.com/pthaike/WeBus/blob/master/imgs/13.jpg)
![User Info](https://github.com/pthaike/WeBus/blob/master/imgs/14.jpg)