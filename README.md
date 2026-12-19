# 基于SpringBoot+Vue的智慧公交运行管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向城市公交运营调度与后台管理场景的智慧公交运行管理平台，针对传统公交基础台账分散、线路站点编排繁琐、人工排班调度效率低以及在途车辆运行状态难以实时掌握等痛点，将线路与站点管理、车辆与司机资产绑定、日常发车与完工回场调度、实时运行监控可视化以及线路运营健康评估整合于统一前后端分离工程中，构建“基础配置—线路编排—排班调度—实时监控—智能运维”的完整运营闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 Spring Security 与 JWT 实现无状态鉴权与角色权限隔离，支持管理员（ADMIN）与调度员（DISPATCHER）协同作业；内置站点经纬度与上下行站序编排、手动发车与自动班次生成、完工收车资源释放及脏数据清理归档等核心业务规则，适合作为毕业设计、课程设计与智慧交通信息化实践参考。

## 主要功能模块

- **统一认证与权限管理**：支持管理员（ADMIN）与调度员（DISPATCHER）账号登录退出，基于 Spring Security + JWT 无状态令牌校验与用户/角色/菜单权限控制，并留存系统操作日志
- **首页运行数据看板**：实时汇总线路、站点、车辆、司机核心指标，并集成 ECharts 多维统计图表（各线路运力与班次对比、车辆占比环形图、发车时段分布趋势、运营状态分布），帮助调度人员快速掌握全局态势
- **公交站点信息管理**：支持站点的分页检索、新增、编辑与注销删除，维护站点名称及地理经纬度坐标，为线路站点编排与大屏轨迹展示提供基础坐标数据
- **公交线路基础管理**：支持线路代码、名称及首末班运营时间等基础规则的增删改查与关键字检索，提供全量线路下拉数据支撑车辆与调度绑定
- **线路站点关联编排**：支持按指定线路维护途经站点集合及上下行停靠顺序，动态调整站序后实时同步至调度运行与实时监控轨迹展示
- **车辆资产与线路绑定**：支持新增购置车辆登记、车牌号与所属线路维护、车辆与司机绑定及变更调整，支持按线路与关键字分页筛选和报废移除
- **公交司机档案管理**：支持司机姓名、联系方式及在职/休假等服务状态的录入、修改与离职移除，实现司乘人员与运营车辆的规范化联动管理
- **日常排班与出车调度**：支持调度员手动选车派发发车任务、登记班次完工回场并释放车辆与司机资源，支持按线路与状态分页查询运行记录及清理错误调度历史
- **实时监控可视化大屏**：基于站点经纬度坐标动态展示全路网在线公交车辆实时位置与运行明细，支持按单一线路细化追踪车距分布并联动展示发车动态与运量里程统计报表
- **智能运营与健康评估**：支持遍历评估全市及单条线路的运营健康状况与评分，提供按时间间隔自动生成模拟班次及运维级脏数据清理归档功能

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis-Plus 3.5.1 + Spring Security + JWT + Lombok
- **前端**：Vue 3.5 + TypeScript + Vue Router 4 + Pinia + Element Plus + ECharts + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/1-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="1-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/%E7%B3%BB%E7%BB%9F%E9%A6%96%E9%A1%B5.png" alt="系统首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/3-%E8%BF%90%E8%A1%8C%E7%9B%91%E6%8E%A7.png" alt="3-运行监控" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/4-%E7%BA%BF%E8%B7%AF%E7%AE%A1%E7%90%86.png" alt="4-线路管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/5-%E8%BD%A6%E8%BE%86%E7%AE%A1%E7%90%86.png" alt="5-车辆管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/6-%E5%8F%B8%E6%9C%BA%E7%AE%A1%E7%90%86.png" alt="6-司机管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/7-%E8%BF%90%E8%90%A5%E7%AE%A1%E7%90%86.png" alt="7-运营管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/8-%E8%BF%90%E8%A1%8C%E8%BD%A6%E8%BE%86%E6%98%8E%E7%BB%86.png" alt="8-运行车辆明细" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartbus/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
