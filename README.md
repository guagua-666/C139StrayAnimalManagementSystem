<p><h1 align="center">139.流浪动物管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于ssm的流浪动物管理系统：前端 jsp、jquery，后端 maven、springmvc、spring、mybatis；角色分为管理员、用户；集成收养狗狗、送养狗狗、疫苗管理等功能于一体的系统。

### 访问与账号

- 用户端访问地址：http://localhost:8080/ssm-adopt/frontPage/login.jsp
- 管理后台访问地址：http://localhost:8080/ssm-adopt/
- 用户：jack 123456
- 管理员：2018 123456

### 技术实现

- 前端：JSP / jQuery
- 后端：SpringMVC + Spring
- 数据访问：MyBatis
- 项目类型：SpringMVC Web 应用

### 核心代码模块

- 核心类：AdoptController、BaseController、CenterController、CommentController、DogController、UserController、VaccineController、TAdminMapper、TCommentMapper、TCommentMapperCustom、TDogMapper、TDogUserMapper
- 页面文件：index.jsp、adoptDog.jsp、article.jsp、article_details.jsp、comment.jsp、dogInfo.jsp、login.jsp、commonFooterJS.jsp、commonHeaderCSS.jsp、menu.jsp

### 主要功能

#### 用户

- 基本功能：登录、退出
- 网站首页：主导航栏，轮播图，文章推荐，关键词搜索，标签云，点击排行，最新文章，站长推荐，最新评论
- 文章：文章列表展示，文章详情，评论，回复
- 收养狗狗：流浪狗列表展示，收养
- 送养狗狗：用户可以将自己的狗狗发布在系统中，填写狗狗资料，其他用户看到可以收养

#### 管理员

- 用户管理：用户信息的增删改查，按用户名模糊查询
- 流浪狗管理：流浪狗信息的增删改查，图片上传，接种
- 疫苗管理：疫苗信息的增删改查，流浪狗接种疫苗列表查询
- 收养记录查询：用户收养记录查询，送养人信息管理
- 留言：用户在前台留言，管理员从管理后台查询用户的留言信息，进行回复或删除操作

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)
