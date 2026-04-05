**项目简介：**  
本项目基于主流的前后端分离架构，采用 **SpringBoot + Vue 技术栈**，配套 **MySQL 数据库**，适用于毕业设计与课题实训开发。  
本人已整理了超 **4000 多套毕业设计源码+论文+开题报告+PPT...**，涵盖 **Java、SpringBoot、Vue、SSM、uni-app 小程序、PHP、Android** 等方向，支持功能修改定制与论文服务。  
**团队提供以下服务：**  
- 项目代码修改与调试  
- 数据库配置与远程协助  
- 论文定制与修改  
**获取更多的4000多套源码或SQL文件请联系：**  
- QQ：3906443360 微信：BesheHelp


# springboot543健康医院门诊在线挂号系统


## 第5章 系统实现

5.1用户信息管理

如图5.1显示的就是用户信息管理页面，此页面提供给管理员的功能有：用户信息的查询管理，可以删除用户信息、修改用户信息、新增用户信息，

还进行了对用户名称的模糊查询的条件

![图1](images/image_0.png)

图5.1 用户信息管理页面

5.2 药品信息管理

如图5.2显示的就是药品信息管理页面，此页面提供给管理员的功能有：查看已发布的药品信息数据，修改药品信息，药品信息作废，即可删除，还进行了对药品信息名称的模糊查询 药品信息信息的类型查询等等一些条件。

![图2](images/image_1.png)

图5.2 药品信息管理页面

5.3医生信息管理

如图5.3显示的就是医生信息管理页面，此页面提供给管理员的功能有：根据医生信息进行条件查询，还可以对医生信息进行新增、修改、查询操作等等。

![图3](images/image_2.png)

图5.3 医生信息管理页面

5.4公告信息管理

如图5.4显示的就是公告信息管理页面，此页面提供给管理员的功能有：根据公告信息进行新增、修改、查询操作等等。

![图4](images/image_3.png)

图5.4 公告信息管理页面

5.5 关键技术难点

用户操作鉴权问题。

技术难点：鉴权是指当前用户是否有权限区访问系统得资源，是指是指验证用户是否拥有访问系统的权利，对用户进行鉴权，防止非法用户占用网络资源，非法用户接入网络，被骗取关键信息。

解决方案：通过设置token以及refreshtoken去防止用户token过期而导致得权限不足现象，当用户得token过期后就用refreshtoken去请求最新得token去赋值给用户得每次请求从而完成页面正常使用，如果refreshtoken也存在过期情况，则跳转到登录界面，防止非法入侵，更加增加系统安全性。

生成token关键代码：

if (apiUserUriMapping == null) {

resultMap.put("StatusCode",

CommonEnum.SIGNATURE_NOT_MATCH.getResultCode());

resultMap.put("AccessToken", "");

resultMap.put("TokenAvailableTime", "");

resultMap.put("Msg", CommonEnum.SIGNATURE_NOT_MATCH.getResultMsg());

} else {

// 创建token

String token = this.tokenService.createToken(cacheService, appid, appkey);

resultMap.put("StatusCode", CommonEnum.SUCCESS.getResultCode());

resultMap.put("AccessToken", token);

resultMap.put("TokenAvailableTime",cacheService.ttl(token,RedisDbConstant.DB_10) + "");  resultMap.put("Msg", CommonEnum.SUCCESS.getResultMsg())。

