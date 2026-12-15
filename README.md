# 基于SpringBoot+微信小程序的干洗店线上服务平台的设计与开发

**项目编号** `A-224`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-224，基于SpringBoot+微信小程序的干洗店线上服务平台的设计与开发」。具体材料以回复为准。

## 项目简介

**用户端（微信小程序）**　消费者使用，浏览服务、下单、支付、查看订单。

**商家端（微信小程序）**　干洗店操作人员使用，接单处理、服务管理、数据统计。

后台管理端（Vue3 + Element Plus Web端）：管理员使用，全局管控。

后端由 ServiceItemController、WxServiceController 承载，对应前端页面 1 个。

#### 适用角色

- **动态菜单**　根据角色权限动态获取菜单。

#### 核心功能

**用户注册与登录**

微信授权一键登录（wx.login获取code，后端换取openid）。登录后获取Token，后续请求携带Token。

**首页**

轮播图展示（商家上传的推广图片）。服务分类展示（衣物洗护、奢侈品保养、家居布艺、鞋类洗护等）。店铺信息展示（名称、地址、营业时间、联系方式）。快捷入口（下单、我的订单、会员中心）。

**服务浏览**

- **每个服务显示**　名称、价格、图片、服务说明、注意事项。
- **搜索功能**　按名称关键字搜索服务。

**在线预约下单**

- 选择服务项目，填写衣物数量。
- **选择取件方式**　上门取件/到店送洗。
- **选择送回方式**　上门送回/到店自取。
- 选择预约取件时间、送回时间。
- 填写取送地址（从地址簿选择或新增）。

查看电子支付凭证与订单编号。

**订单管理**

- **订单列表**　分类展示（全部、待支付、待取件、洗护中、待送达、已完成、已取消）。
- **订单详情**　查看订单信息、洗护进度、取送信息。
- **订单列表（分页、搜索**　订单号/用户名/状态筛选）。

评分（1-5星）+ 文字评价 + 图片上传。

**个人中心**

个人信息管理（昵称、手机号、头像上传）。地址管理（增删改查常用地址）。会员中心（会员等级、积分、优惠券）。

会员等级展示（普通/银卡/金卡/钻石）。

今日订单数、今日营收、待处理订单数。

**订单处理**

订单详情查看（用户信息、衣物信息、取送要求）。更新订单状态（已取件→洗护中→洗护完成→已送达）。

新增服务项目（名称、分类、价格、图片上传、说明）。

**首页数据看板（5-7个图表，一屏展示）**

- **图表1**　近7天订单趋势（折线图）。
- **图表3**　近7天营收趋势（柱状图）。
- **图表4**　服务类别订单占比（饼图）。
- **图表5**　本月用户增长趋势（折线图）。
- **图表6**　热门服务TOP5（横向柱状图）。
- **图表7**　今日关键指标卡片（今日订单、今日营收、总用户数、总商家数）。

- **用户列表（分页、搜索**　用户名/手机号）。

- **商家列表（分页、搜索**　商家名称/联系方式）。

- **服务列表（分页、搜索**　名称/分类筛选）。

新增优惠券（名称、面额、使用条件、有效期、数量）。

发布公告（标题、内容、图片上传）。

- **注意**　在菜单管理和分配菜单的菜单列表中隐藏"菜单管理"选项。

**个人信息管理**

查看/修改个人信息（昵称、手机号、邮箱）。上传头像（上传完成后右上角同步显示）。

#### 系统设计

**通用技术要求**

所有列表页必须有分页功能。图片使用上传组件，不使用URL直接输入。全局时间格式化函数统一处理所有时间格式。搜索条件下拉框宽度合理（不过窄、不过宽）。SQL文件包含充分测试数据，创建时间分布在不同日期（近30天内）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/01.jpg)
[![用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/02.jpg)

[![服务管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/03.jpg)
[![订单管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/04.jpg)

[![列表页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/05.jpg)
[![系统界面7](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/06.jpg)

[![系统界面8](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/07.jpg)
[![演示视频 01:03](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-224/08.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-224」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
