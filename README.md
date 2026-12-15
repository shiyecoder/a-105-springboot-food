# 基于SpringBoot+Vue的天天小吃美食网站设计与开发

**项目编号** `A-105`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-105，基于SpringBoot+Vue的天天小吃美食网站设计与开发」。具体材料以回复为准。

## 项目简介

本系统是一个在线美食购物网站，让用户足不出户即可浏览、搜索和购买美食。系统采用 VUE 框架 + Node.js + MySQL 技术栈，采用 B/S 架构，支持三种角色：管理员、用户（消费者）、商家。

为管理员提供仪表盘、Meishixinxi、角色、菜单、订单、Shangjia等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　管理整个系统后台，包括商家管理、用户管理、美食信息管理、订单管理、系统内容管理等。
- **用户（消费者）**　浏览美食信息、搜索美食、购买美食、管理购物车和订单、留言、管理个人信息。
- **商家**　发布和管理美食信息、管理美食分类、处理订单和发货。

#### 核心功能

"天天小吃"美食网站设计与开发。

**系统登录**

支持管理员、用户、商家三种角色登录。输入用户名和密码进行身份验证。账号密码与数据库比对，匹配成功则进入对应主界面。输入错误提示相应错误信息（未输入用户名/密码/未选择角色）。

**用户注册**

新用户可通过填写个人信息注册账号。注册时需输入两次密码，系统校验两次密码是否一致。

**商家注册**

新商家可通过填写商家信息注册账号。注册成功后提示"注册成功"，可使用商家角色登录系统。

编辑商家信息（商家账号、密码、姓名、头像、联系电话、商铺地址、余额）。

**美食信息管理**

- 查看所有商家发布的美食信息。
- 对美食信息进行增删改查操作。
- **美食信息包括**　美食名称、美食分类、特色、图片、创造来源、历史故事、商家账号、商家姓名、价格、赞/踩数、点击次数等。
- 发布新美食（名称、分类、特色、图片、创造来源、历史故事、价格）。

**系统管理**

- **关于我们**　添加和编辑"关于我们"页面内容。
- **轮播图管理**　添加、编辑和管理首页轮播图。
- **美食资讯管理**　发布和管理美食资讯（标题、简介、图片、内容）。

**订单管理**

查看订单详情（订单状态、支付状态等）。为已支付的订单进行发货操作。

导航菜单（购物车、在线留言、关于我们等入口）。

记录美食点击次数和最近点击时间。

根据搜索结果查看美食信息。

查看购物车列表（商品名称、图片、购买数量、单价、会员价、商户名称、商品类型）。

从购物车或美食详情页发起购买。

**支付功能**

需确保账户余额充足才能完成支付。支付成功后订单状态变更为"已支付"。支付前需用户确认（"确定支付?"弹窗）。支持多种充值渠道为账户充值余额。

查看资讯详情（标题、简介、图片、内容）。

查看网站"关于我们"页面信息。

**商家主页**

商家登录后进入商家管理主界面。包含美食分类管理、美食信息管理、订单管理等功能入口。

- **状态驱动**　1 个字段使用枚举值表达业务状态（如 menu.menu_type），状态流转在服务层集中处理，前端只做展示。

#### 业务流程与规则

系统与数据库存储的信息进行比对。

系统确认修改内容是否符合要求。

系统从数据库中删除对应数据。

**购买支付流程**

用户选择美食加入购物车或直接购买。系统检查账户余额是否充足。余额充足 → 扣款，订单状态变为"已支付"。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/02.jpg)

[![演示视频 00:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/03.jpg)
[![演示视频 00:45](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/04.jpg)

[![商家管理界面图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/05.jpg)
[![用户管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/06.jpg)

[![美食分类管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/07.jpg)
[![美食管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/08.jpg)

[![留言板界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/09.jpg)
[![订单管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-105/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 功能要点

- 公共功能

- 管理员功能模块

- 用户（消费者）功能模块

- 商家功能模块

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-105」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
