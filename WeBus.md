#WeBus客户端运行实例 ![logo](https://github.com/pthaike/WeBus/blob/master/imgs/webus_small.png)
## 功能

>+ 地图路线查询：公交查询、到站时间预测
>+ 查询公交上的拥挤情况：站点拥挤、时间段拥挤
>+ 信息：公告、用户评论、事故预警
>+ 用户信息：账号管理、绑定交通卡和查询

##首页
![User Interface](https://github.com/pthaike/WeBus/blob/master/imgs/home.png)

##公交路线查询
>功能：查询任意两个地点的公交路线，提供简洁的用户界面，并可以查看公交预计到达时间

![User Interface](https://github.com/pthaike/WeBus/blob/master/imgs/line.png)

输入起点站“静安寺”和终点站“上海站”，可在地图上公交乘坐路线，并显示预计到达时间，查询后的界面为

![User Interface](https://github.com/pthaike/WeBus/blob/master/imgs/3.jpg)

###路线详情查询
>功能：查看详细公交路线方案，地图上显示用户应该在哪里搭乘和在哪里换乘

![Drive Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/detail.png)

点击地图上的“->”箭头，地图上显示从静安寺到达静安寺站的行走方案

###路线拥挤查询
>功能：提供给用户路线和站点拥挤度的查询
>+ 路线上每个站点车上的拥挤程度
>+ 根据每天日期（周一到周日）提供相应的数据，6点到24点每个时间段路线上的拥挤度

![Bus Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/crowd.png)

查询到9号线拥挤情况，左边是到每个站点时车上拥挤度，右边是每个时间段拥挤情况，其中8点到9点最拥挤

![Bus Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/7.jpg)

###支持双语
>功能：对于国际化都市上海，提供双语版本app，如需要，可支持更多语言版本

![Walk Line Search](https://github.com/pthaike/WeBus/blob/master/imgs/lang.png)


###用户注册登录
>功能：提供用户注册登录
>+ 管理用户的评论信息和公交卡信息，根据用户的乘车习惯，为其推荐路线。
>+ 防止用户的垃圾评论，对于发布垃圾广告和垃圾信息的用户，注销其账户。

![sign in](https://github.com/pthaike/WeBus/blob/master/imgs/15.jpg)
![sign up](https://github.com/pthaike/WeBus/blob/master/imgs/14.jpg)


###公告信息查看
>功能：为公交调度部门提供接口来进行信息发布，用户可以浏览信息得到公交的调整情况

![Notice](https://github.com/pthaike/WeBus/blob/master/imgs/8.jpg)

###用户评论信息查看
>乘客可以查看其他乘客的评论，根据情况来选择自己的出行路线

![Crowd Serach](https://github.com/pthaike/WeBus/blob/master/imgs/9.jpg)

###用户点评公交
>+ 这是重要的组成部分，用户可以浏览评论信息，并且对公交路线进行评论
>+ 点评包括公交路线的拥堵情况、车上人流量的拥堵情况、车内环境和驾驶员礼仪
>+ 收集到的信息可以反馈给公交调度部门，实时地调整公交运行。
>+ 循环数据生态链，得到的数据也是我们进行建模的重要特征，分析拥堵情况的一个重要因素

![Crowd Serach](https://github.com/pthaike/WeBus/blob/master/imgs/comment.jpg)

###事故预警
>功能：服务器从Yahoo API获取实时的天气情况，如果是糟糕的天气，如暴风雨或者大风，像用户提供以往容易发生交通事故的地段，从而让用户合理安排自己的出行

![Crowd Serach](https://github.com/pthaike/WeBus/blob/master/imgs/11.jpg)

如图显示了暴雨天时2015年3月18日和4月29日发生的交通事故情况，显示了地点信息，提醒用户

###用户信息管理
功能：
>+ 用户可以管理自己的账户信息。
>+ 查询公交卡信息，查询公交卡余额和消费情况
>+ 对app的使用进行反馈

![User Info](https://github.com/pthaike/WeBus/blob/master/imgs/12.jpg)

>我们为用户提供了一个信息管理界面，用户可以绑定自己的公交卡，查询公交卡的消费情况和剩余金额

##创新性
>公交优先：创意方案的目标主体

>数据分析：创意方案的技术内核

>功能改善：创意方案的具体实施

>事故预警：创意方案的特色价值

>数据沉淀：创意方案的未来目标

>公共服务：创意方案与智慧城市