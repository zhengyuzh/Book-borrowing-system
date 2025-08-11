# 微信下小程序图书借阅管理系统 【系统介绍 + 使用说明 】

## 系统介绍
### 一、系统功能规划  <br>
  用户端（小程序端）  <br>
● 首页：公告轮播图、图书推荐  <br>
● 图书管理：图书列表（分类、搜索、分页）、图书详情（封面、简介、状态）  <br>
● 借阅功能： 借阅申请（借阅按钮、预约）、借阅记录查看、归还操作  <br>
● 公共功能：、浏览公告、 查询公告  <br>
● 我的： 我的借阅（状态：已借/已归还/超期）、 用户资料管理(密码修改、头像修改、余额充值、账号信息等)、我的收藏、用户反馈  <br>

管理后台（PC 端，基于 Vue + SpringBoot）  <br>

● 分类管理：增删改查  <br>
● 图书管理：增删改查  <br>
● 用户管理：注册信息  <br>
● 借阅记录管理：审核、归还记录等  <br>
● 系统设置：公告、轮播图、数据可视化统计等  <br>

### 二、技术架构设计
1. 小程序端  <br>
● 框架：原生微信小程序    <br>
● UI：使用原生组件    <br>
● 接口：RESTful API（通过 wx.request 请求）  <br>

2. 后端  <br>
● 框架：Spring Boot + MyBatis-Plus  <br>
● 权限：JWT 登录验证  <br>
● 数据库：MySQL 5.7+  <br>
● 缓存：Redis（加速图书列表查询，可选）  <br>
● 文件存储：OSS 或本地，支持图书封面上传  <br>

3. 管理后台
● Vue 2 + Element UI   <br>
● 登录权限：Token 校验  <br>
● 表格分页查询、图书管理、借阅记录一应俱全   <br>

 ### 三、开发过程记录
 这里记录了这个系统的详细开发过程，从开始的系统功能划分，到系统的架构设计 以及 数据库的设计等。可以参考学习~
 
文章传送门: <a href ="https://mp.weixin.qq.com/s/GlYWGj2kmdtYkVlPp2DSjg" >【阶段一】记录微信小程序图书借阅管理系统开发过程 SpringBoot + Vue 前后端分离 【含源码 + 文档】</a>  <br>

文章传送门: <a href ="https://mp.weixin.qq.com/s/FJ_x0JjCVvDgFtMpCkyU5g" > 【阶段二】记录微信小程序图书借阅管理系统开发过程 ~功能模块开发进度说明【含源码 + 文档】</a>  <br>

文章传送门: <a href ="https://mp.weixin.qq.com/s/16-V7-nyUlNOVsxTKhL_aw" >  【阶段三】记录微信小程序图书借阅管理系统开发过程 ~SpringBoot + Vue【含源码 + 文档】</a>  <br>


 ### 四、实现效果演示

小程序手机实现效果演示: <a href ="https://b23.tv/9d188ZC" >B站传送门</a>  <br>
后台管理实现效果演示: <a href ="https://b23.tv/bAOMHv1" >B站传送门</a>  <br>

小程序页面效果展示
<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/27474c1d-2e88-44fc-911a-b76bec381aec" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/efc948a2-cdd5-4b5f-b94d-8a55958cbb36" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/fa67c654-ab9c-49fc-b360-eb18fc90ee4c" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/d483c6dd-a009-49ff-9a98-40b54c5af66e" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/f27e4730-e4db-404e-ba95-050751b4c097" />

菜单分类模块
这里使用一级和二级菜单，二级菜单下是具体的书籍信息。采用经典的导航栏模式~
<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/0ef043d9-e25f-4174-9343-c45619deccbf" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/7d1303bf-d119-4758-83d6-1dcd81bbf3bd" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/aeb66835-3b79-422a-a490-f72e54372363" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/64272c34-5d58-47e2-915c-87e2bca622e8" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/de4d7f24-1561-4a6f-8d86-49da405f36df" />

<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/fdefe5b0-52d0-4202-a9f4-0884d85879f1" />


后台管理页面效果演示
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/c59ed488-34fc-4745-bc80-03d00703aa90" />
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/d72c26d2-3754-432c-a913-d5df2ea6ef4a" />
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/01607173-c148-478d-baa0-5c9b47b3fd36" />
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/a633cf8d-de87-4872-814c-0d6fba211c98" />
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/7dd339d1-cedb-42aa-b641-54993672e7ea" />
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/30964a2d-5b34-4b51-aedc-4a49571aa42c" />
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/1ef093e5-48fa-46ad-9afd-071f0211a46b" />
<img width="2560" height="1271" alt="image" src="https://github.com/user-attachments/assets/6bb2fa9e-1148-4317-ae4f-602f331d59ff" />




## 系统源码 + 使用说明

### 系统源码
<img width="920" height="356" alt="image" src="https://github.com/user-attachments/assets/adb07e81-96d9-470a-b52e-cbc3b198f675" />

后端项目结构
<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/89e8c24d-0828-42bb-ad07-caca208ab198" />

前端项目结构
<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/39f3b933-122c-4893-bd64-4806fc33e9d4" />

小程序项目结构
<img width="1080" height="587" alt="image" src="https://github.com/user-attachments/assets/cfa8dea3-ff05-4460-9906-220d863ef719" />

### 使用说明
开发文档详细记录说明

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/b2d7f06d-f5d3-440e-b5d6-26405a6a34a2" />
<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/e5caaadf-8843-4858-91f9-115a8c94038f" />



## 获取源码
可添加本人联系方式：18348375641 （同微信）、即可获得改项目完整源码~  <br>


公众号：**乡下小哥编程**。关注即可获得300G免费学习资料，更有更多毕业设计项目源码 + 论文相关经验分享。

![8b174b84103a45ddb2513cd954223f87](https://github.com/user-attachments/assets/6ba30ec6-5460-449c-99ff-79dd993cbdad)
