📄 个人Web系统（主系统 + 模块化扩展）项目文档 V0.0
**一、项目概述**

项目名称： Personal Web

项目目标：
构建一个个人统一Web平台（主系统），用于整合多个功能模块，例如：

✅ 个人主页 / 仪表盘
✅ 视频订阅聚合系统（后续接入）
⏳ 其他扩展（笔记 / 工具 / AI）

**二、核心设计理念（很重要）**
🧠 模块化架构（核心思想）

系统分为两层：

[ 主系统 ]
        ↓
[ 功能模块 ]
        ↓
[ 后端统一服务 ]

主系统负责：
页面框架
路由管理
用户状态
UI布局

模块负责：
独立功能（如视频聚合）
独立页面
独立数据逻辑

👉 类似：

Notion（一个平台多个功能）
YouTube（首页 / 订阅 / 历史）

**三、系统架构**
3.1 总体架构
[ React 主系统（Shell） ]
        ↓
[ React 功能模块（Module） ]
        ↓
[ Spring Boot API 网关层 ]
        ↓
[ Service 层（视频/用户等） ]
        ↓
[ 数据库 ]

**四、技术栈**
前端
核心框架：React
路由：React Router
UI：Ant Design / MUI
状态管理：Zustand（推荐轻量）
后端
框架：Spring Boot
架构：RESTful API
定时任务：Spring Scheduler
数据库
MySQL / PostgreSQL

**五、主系统功能设计（当前重点）**
5.1 首页（Dashboard）

模块：

欢迎信息
快捷入口（跳转各模块）
最近活动（后续接视频）

5.2 导航系统
左侧菜单（推荐）
首页 Dashboard
视频订阅（未来模块）
收藏
设置

5.3 用户系统（简化版）
单用户模式
本地存储 / 简单登录

**六、前端结构设计（模块化重点）**
src/
├── core/                # 主系统核心
│   ├── layout/          # 页面框架
│   ├── router/          # 路由
│   └── store/           # 全局状态
│
├── modules/             # 功能模块（重点）
│   ├── dashboard/
│   ├── video/           # 视频聚合模块（未来）
│   └── settings/
│
├── components/          # 通用组件
│
└── App.jsx

**七、后端结构设计（支持模块化）**
com.example.system
│
├── controller/
│   ├── user/
│   ├── video/
│
├── service/
├── repository/
├── entity/
├── scheduler/
└── config/

**八、模块接入规范（关键设计）**

为了让“视频聚合系统”以后能无缝接入：

模块必须遵守：
独立路由
 /video/*
独立API前缀
 /api/video/*
独立状态管理

👉 不污染全局 store

**九、视频聚合模块（预留设计）**
模块名称：

video-module

功能（后续实现）：
视频流
订阅管理
标签系统
页面结构：
VideoModule/
├── pages/
│   ├── Feed.jsx
│   ├── Subscriptions.jsx
│   ├── Favorites.jsx

**十、主页面（Dashboard）设计建议**
推荐布局：
--------------------------------
| Sidebar |     Header         |
--------------------------------
|         |                    |
|         |   Dashboard       |
|         |                    |
--------------------------------
Dashboard内容建议：
📊 今日更新视频（未来接入）
⭐ 收藏内容
🔗 快捷入口

**十一、开发阶段规划**
阶段1（当前）

👉 只做主系统

React 框架
页面布局
路由系统
Dashboard 页面
阶段2

👉 接入视频模块

后端 API
数据库
视频展示
阶段3
优化 UI
标签系统
性能优化

**十二、关键设计原则**
❗ 1. 不要把视频逻辑写进主系统

👉 主系统 = 壳
👉 视频 = 插件

❗ 2. 路由必须提前规划

否则后面会重构

❗ 3. API分层
 /api/core/*
 /api/video/*
十三、未来扩展方向
🧠 AI总结视频
📝 笔记系统
📅 日程管理
📱 移动端适配
