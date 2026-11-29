<div align="center">

# api工厂 · Web SDK

### `apifm-webapi`

**开放的 SaaS 开发平台 · 只需前端开发，开箱即用的后台，自由开发的全端应用**

无需写接口，无需买服务器，Web / H5 / Vue / 纯 HTML 一套数据全搞定。

[![npm version](https://img.shields.io/npm/v/apifm-webapi.svg?style=for-the-badge&logo=npm&color=cb3837)](https://www.npmjs.com/package/apifm-webapi)
[![npm downloads](https://img.shields.io/npm/dm/apifm-webapi.svg?style=for-the-badge&logo=npm&color=blue)](https://www.npmjs.com/package/apifm-webapi)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=for-the-badge)](#-授权协议)
[![GitHub stars](https://img.shields.io/github/stars/gooking/apifm-webapi?style=for-the-badge&logo=github)](https://github.com/gooking/apifm-webapi)

[**🌐 访问官网**](https://www.it120.cc/) ·
[**📖 SDK 文档**](https://api.it120.cc/doc.html) ·
[**🧪 在线调试**](https://www.it120.cc/) ·
[**📦 开源项目大全**](https://www.it120.cc/help/uq920k.html)

<br/>

> ### 👉 [前往官网 www.it120.cc，免费注册，获取你的专属域名](https://www.it120.cc/)

</div>

---

## 📑 目录

- [✨ 平台简介](#-平台简介)
- [🚀 快速开始](#-快速开始)
- [🧭 SDK 使用说明](#-sdk-使用说明)
- [🤖 AI 一键开发（MCP）](#-ai-一键开发mcp)
- [📤 返回值说明](#-返回值说明)
- [🧩 为什么选择 api工厂](#-为什么选择-api工厂)
- [🌍 全平台 SDK](#-全平台-sdk)
- [📦 开源项目大全](#-开源项目大全)
- [💬 交流与支持](#-交流与支持)
- [🔗 相关资源](#-相关资源)
- [📄 授权协议](#-授权协议)

---

## ✨ 平台简介

**api工厂** 提供现成的 SaaS 管理后台，并开放全部前后台接口与 SDK。你专注写前端，小程序、App、H5、网站共用一套数据。

| | |
| :-- | :-- |
| 🖥️ **现成后台** | 登录后台即可维护商品、订单、用户、内容等数据，可视化管理，也可用后台 SDK 自建后台，或让 AI 帮你管理 |
| 🔌 **接口全开放** | 全部前台、后台接口开放。不用我们的后台，也能自己开发全功能后台，或集成进 ERP 等现有系统 |
| ⚡ **零服务器** | 无需服务器与运维知识，有前端基础就能上手 |
| 🎨 **前端自由** | 界面与交互完全自己定义，SDK 只负责数据 |
| 🤖 **AI 友好** | 内置 MCP 服务，让 AI 自动检索 SDK 方法并生成调用代码 |

当前仓库 `apifm-webapi` 是面向 **Web / H5** 的 SDK，所有基于浏览器访问的应用都可以使用它快速开发。

---

## 🚀 快速开始

只需 4 步，从注册到跑通第一个接口。

1. **注册并登录** [管理后台](https://www.it120.cc/)，免费会员即可体验。
2. **获取专属域名与商户 ID**：后台左侧菜单 `工厂设置 → 商户信息`，复制 **专属域名（subDomain）** 与 **商户 ID**。
   > 专属域名默认是 32 位，可自行改成更短、好记的域名，改完后代码里要同步替换。
3. **安装 SDK**：`npm install apifm-webapi`，纯 HTML 只需引入一个 js 文件。
4. **初始化并调用**：先 `init('你的subDomain')`，再 `setMerchantId(你的商户ID)`，然后调用 `banners()` 等方法读写数据。

在后台修改商品、Banner、内容，应用端会立即同步，发布无需改代码。

---

## 🧭 SDK 使用说明

### 方式一：Vue / H5（npm）

**1. 安装**

```bash
npm install apifm-webapi
```

**2. 全局初始化**，在 `main.js` 中设置专属域名与商户 ID，并挂载到 Vue 原型上：

```javascript
import WEBAPI from 'apifm-webapi'
WEBAPI.init('你的subDomain')
WEBAPI.setMerchantId(你的商户ID)
Vue.prototype.$wxapi = WEBAPI
```

**3. 调用方式一：无需引入**，在组件内通过 `this.$wxapi` 直接调用：

```javascript
const res = await this.$wxapi.banners()
if (res.code == 0) {
  this.banners = res.data
}
```

**4. 调用方式二：按需引入**，已全局初始化，无需再次 `init`：

```javascript
const WXAPI = require('apifm-webapi')
const res = await WXAPI.banners()
```

> 开源参考：[vueMinishop（GitHub）](https://github.com/gooking/vueMinishop) · [码云镜像](https://gitee.com/javazj/vueMinishop)

### 方式二：纯 HTML（无需 npm、无需打包）

**1. 引入 js 文件**，每个页面只引入一个，之后即可使用全局变量 `APIFM`：

```html
<script src="https://www.apifm.com/apifm.min.js"></script>
```

**2. 初始化**，在调用任何接口之前执行一次：

```javascript
APIFM.init('你的subDomain')
APIFM.setMerchantId(你的商户ID)
```

**3. 调用方法**，所有方法以 `APIFM.方法名(参数)` 调用，返回 Promise：

```javascript
// 写法一：then
APIFM.banners().then(res => {
  if (res.code == 0) console.log(res.data)
  else console.error(res.msg)
})

// 写法二：async / await
const res = await APIFM.banners()
```

**4. 常见问题**

- 提示 `APIFM is not defined`：script 路径不对，或代码写在了引入之前。
- 不要用 `file://` 直接打开页面，建议使用本地服务器。
- 出现跨域报错：请在后台确认域名访问设置。

### 方式三：Node / 打包工具（CommonJS）

```javascript
const WEBAPI = require('apifm-webapi')
WEBAPI.init('你的subDomain')
WEBAPI.setMerchantId(你的商户ID)

WEBAPI.banners().then(res => {
  console.log(res)
}).catch(err => {
  console.error(err)
}).finally(() => {
  console.log('request complete!')
})
```

---

## 🤖 AI 一键开发（MCP）

在你的 AI 开发工具里添加下面的 MCP 配置，AI 会自动检索合适的 SDK 方法并完成调用，你只需要说出需求，例如「开发一个 3 级商品分类页面」。

支持 Cursor、Claude、Trae、Qoder、Windsurf、Codex、Kiro、Copilot。

```json
{
  "mcpServers": {
    "api工厂": {
      "type": "http",
      "url": "https://common.apifm.com/你的subDomain/mcp/endpoint",
      "autoRecall": true
    }
  }
}
```

---

## 📤 返回值说明

所有 SDK 方法返回 Promise，数据结构为 `{ code, data, msg }`：

| 字段 | 说明 |
| :-- | :-- |
| `code` | 错误码。`0` 表示操作成功，其他数字均表示错误 |
| `msg` | `code` 不为 `0` 时，返回具体的错误说明 |
| `data` | `code` 为 `0` 时的业务数据，你需要的数据都在这里 |

---

## 🧩 为什么选择 api工厂

| 维度 | 传统 SaaS 产品 | api工厂 |
| :-- | :-- | :-- |
| **产品形态** | 完整封装的系统，只能在既定功能内操作 | 灵活的开发平台，可二次开发与深度定制 |
| **自由度** | 受限于固定界面与功能模块 | 通过 SDK 快速集成功能，界面与交互完全自己定义 |
| **目标用户** | 普通用户、企业管理者 | 开发者与技术团队 |
| **接口开放度** | 通常仅开放有限接口 | 开放全部前台、后台接口，可自建后台或集成进现有系统 |

---

## 🌍 全平台 SDK

覆盖微信小程序、支付宝小程序、抖音小程序、QQ 小程序、H5 / Web、uni-app、Flutter、Android / iOS、鸿蒙 HarmonyOS。

| 平台 | 包名 | 安装 |
| :-- | :-- | :-- |
| **H5 / Web（本仓库）** | [`apifm-webapi`](https://github.com/gooking/apifm-webapi) | `npm install apifm-webapi` |
| 微信小程序 | [`apifm-wxapi`](https://github.com/gooking/apifm-wxapi) | `npm install apifm-wxapi` |
| 抖音小程序 | `apifm-ttapi` | `npm install apifm-ttapi` |
| uni-app | `apifm-uniapp` | `npm install apifm-uniapp` |
| Flutter | [`apifm`](https://github.com/gooking/apifm-flutter) | `flutter pub get`（`apifm: ^0.0.5`） |
| 纯 HTML | `apifm.min.js` | `<script src="https://www.apifm.com/apifm.min.js"></script>` |

镜像仓库：[GitHub](https://github.com/gooking/apifm-webapi) · [码云](https://gitee.com/javazj/apifm-webapi)

---

## 📦 开源项目大全

以下前端项目的后端全部由 [api工厂](https://www.it120.cc/) 驱动，**无需自建服务器，克隆代码即可运行**。完整清单见 [开源项目大全](https://www.it120.cc/help/uq920k.html)。

### 🧭 快速选型

| 你的需求 | 推荐项目 |
| :-- | :-- |
| 照片浏览 / 交易（AI 人脸识别找照片） | 光影集市 |
| 盲盒交友社交小程序 | 盲盒交友（uni-app） |
| 生成 SEO 友好的纯静态官网 | 静筑 Apistatic（CLI 工具） |
| 微信小程序商城 | wechat-app-mall、天使童装、fire-shop-lite |
| 餐饮扫码点餐 | bee、面馆风格点餐 |
| 跨端商城（一套代码多端发布） | 天使童装 uni-app 版、简约商城 |
| Flutter 原生 App | apifm-flutter-demo、仿瑞幸咖啡、FireShop |
| H5 商城 | vueMinishop、v-shop |
| 企业官网 / 个人展示 | qiyeweizan、WX、moments |
| 行业场景（健身 / 棋牌室 / 酒店 / 烘焙 / 回收 / 饭卡） | 见下文行业场景分类 |

### 🔥 最新重点项目

| 项目 | 简介 | 链接 |
| :-- | :-- | :-- |
| **光影集市**<br/>照片浏览与交易小程序 | 摄影师上传作品，用户通过浏览或 **AI 人脸识别** 找到与自己相关的照片，加入购物车后用账户余额支付，购买后下载原图到相册 | [GitHub](https://github.com/gooking/photo-trading) · [码云](https://gitee.com/javazj/photo-trading) · [GitCode](https://gitcode.com/gooking2/photo-trading) |
| **盲盒交友（uni-app）**<br/>盲盒玩法 + 匿名社交 | 用户把自己的信息投放到「盲盒」，其他用户消耗解锁次数后随机解锁，形成双向匿名交友体验 | [GitHub](https://github.com/gooking/blindBoxDating) · [码云](https://gitee.com/javazj/blindBoxDating) · [GitCode](https://gitcode.com/gooking2/blindBoxDating) |
| **静筑 Apistatic**<br/>一键生成纯静态站点的 CLI | 对接 api工厂开放 API，一键生成整套纯静态 HTML 站点，可部署到 GitHub Pages、OSS、CDN，天然 SEO 友好。支持全量 / 增量构建、自定义 Nunjucks 主题模板、文章图片自动本地化 | [GitHub](https://github.com/gooking/apistatic) · [码云](https://gitee.com/javazj/apistatic) · [GitCode](https://gitcode.com/gooking2/apistatic) |

### 💬 微信小程序

**商城类**

| 项目 | 链接 |
| :-- | :-- |
| **wechat-app-mall**（微信商城小程序） | [GitHub](https://github.com/EastWorld/wechat-app-mall) · [码云](https://gitee.com/javazj/wechat-app-mall) · [GitCode](https://gitcode.com/gooking2/wechat-app-mall) |
| **TianguoguoXiaopu**（天使童装商城） | [原版](https://github.com/walcer/TianguoguoXiaopu) · [升级改进版](https://github.com/gooking/TianguoguoXiaopu) |
| **fire-shop-lite**（轻量商城） | [GitHub](https://github.com/thundersword/fire-shop-lite) |
| **orange-housekeeper-applet**（橙子管家） | [码云](https://gitee.com/lanyanys/orange-housekeeper-applet) |

**餐饮点餐类**

| 项目 | 链接 |
| :-- | :-- |
| **bee**（扫码点餐） | [GitHub](https://github.com/woniudiancang/bee) · [码云](https://gitee.com/woniudiancang/bee) · [GitCode](https://gitcode.com/gooking2/bee) |
| **面馆风格点餐小程序** | [码云](https://gitee.com/javazj/noodle_shop_procedures) |
| **点餐 Demo 演示** | [GitHub](https://github.com/EastWorld/wechat-app-order) |

**名片分享**

| 项目 | 链接 |
| :-- | :-- |
| **visitingCard**（名片分享小程序） | [GitHub](https://github.com/gooking/visitingCard) · [码云](https://gitee.com/javazj/visitingCard) · [GitCode](https://gitcode.com/gooking2/visitingCard) |

**企业 / 个人展示**

| 项目 | 链接 |
| :-- | :-- |
| **WX** | [GitHub](https://github.com/wangwenzhiwwz/WX) |
| **qiyeweizan**（企业微站） | [GitHub](https://github.com/gooking/qiyeweizan) · [码云](https://gitee.com/javazj/qiyeweizan) |
| **moments** | [GitHub](https://github.com/gooking/moments) · [码云](https://gitee.com/javazj/moments) |

**行业场景**

| 项目 | 链接 |
| :-- | :-- |
| **健身房小程序**（Fitness_wxApp） | [GitHub](https://github.com/Mocha-L/Fitness_wxApp) |
| **无人棋牌室** | [GitHub](https://github.com/gooking/wurenqipai) · [码云](https://gitee.com/javazj/wurenqipai) |
| **酒店客房服务小程序** | [GitHub](https://github.com/gooking/hotelRoomService) · [码云](https://gitee.com/javazj/hotelRoomService) |
| **面包店风格小程序** | [GitHub](https://github.com/gooking/bread) · [码云](https://gitee.com/javazj/bread) |

### 🔀 uni-app 跨端项目

| 项目 | 链接 |
| :-- | :-- |
| **天使童装 uni-app 版**（uni-app-mall） | [GitHub](https://github.com/gooking/uni-app-mall) · [码云](https://gitee.com/javazj/uni-app-mall) |
| **简约商城**（uni-app--mini-mall） | [GitHub](https://github.com/gooking/uni-app--mini-mall) · [码云](https://gitee.com/javazj/uni-app--mini-mall) |
| **仿海底捞订座排队**（dingzuopaidui） | [GitHub](https://github.com/gooking/dingzuopaidui) · [码云](https://gitee.com/javazj/dingzuopaidui) |
| **旧物回收 / 废品回收**（recycle） | [GitHub](https://github.com/gooking/recycle) · [码云](https://gitee.com/javazj/recycle) |
| **会员卡（饭卡）储值消费系统**（mealcard） | [GitHub](https://github.com/gooking/mealcard) · [码云](https://gitee.com/javazj/mealcard) · [GitCode](https://gitcode.com/gooking2/mealcard) |

> 盲盒交友也是 uni-app 项目，介绍见「最新重点项目」。

### 🌐 H5 项目

| 项目 | 链接 |
| :-- | :-- |
| **vueMinishop**（Vue H5 商城） | [GitHub](https://github.com/gooking/vueMinishop) · [码云](https://gitee.com/javazj/vueMinishop) |
| **v-shop**（Vue 商城） | [GitHub](https://github.com/JoeshuTT/v-shop) · [码云](https://gitee.com/joeshu/v-shop) |

### 📱 Flutter App 项目

| 项目 | 链接 |
| :-- | :-- |
| **apifm-flutter-demo**（api工厂 Flutter 示例） | [GitHub](https://github.com/gooking/apifm-flutter-demo) |
| **仿瑞幸咖啡 App**（flutter_luckin_coffee） | [GitHub](https://github.com/meetqy/flutter_luckin_coffee) · [码云](https://gitee.com/meetqy/flutter_luckin_coffee) |
| **FireShop**（Flutter 商城） | [GitHub](https://github.com/z251257144/FireShop) |

### 🧩 其他平台小程序

| 项目 | 链接 |
| :-- | :-- |
| **头条 / 抖音小程序商城**（tt-app-mall） | [GitHub](https://github.com/EastWorld/tt-app-mall) |
| **小红书小程序**（企业微站） | [GitHub](https://github.com/gooking/xhs-qiyeweizan) · [码云](https://gitee.com/javazj/xhs-qiyeweizan) |

> 📢 如果你也有接口使用 api工厂 的优秀开源前端项目，欢迎告诉我们，收录进清单。

---

## 💬 交流与支持

扫码加入企业微信交流群，或添加微信好友，获取技术支持与最新动态。

<div align="center">

| 💼 企业微信交流群 | 👤 添加微信好友 |
| :---: | :---: |
| <img src="https://cdn.nlark.com/yuque/0/2021/png/572726/1638925657534-e0374638-ae10-42cd-b35c-4dba633728b1.png" width="220" alt="企业微信交流群" /> | <img src="https://cdn.nlark.com/yuque/0/2026/png/572726/1768359743269-63d05d92-d809-4b18-8465-6fa0dbc438f4.png" width="220" alt="添加微信好友" /> |

</div>

---

## 🔗 相关资源

| 资源 | 地址 |
| :-- | :-- |
| 🌐 官网 | [https://www.it120.cc/](https://www.it120.cc/) |
| 📖 API 接口文档 | [https://api.it120.cc/doc.html](https://api.it120.cc/doc.html) |
| 📝 功能说明文档 | [instructions.md](instructions.md) |
| 📦 开源项目大全 | [https://www.it120.cc/help/uq920k.html](https://www.it120.cc/help/uq920k.html) |
| 🐙 GitHub | [gooking/apifm-webapi](https://github.com/gooking/apifm-webapi) |
| 🇨🇳 码云 | [javazj/apifm-webapi](https://gitee.com/javazj/apifm-webapi) |

---

## 📄 授权协议

[MIT License](LICENSE) © gooking

<div align="center">

**[🌐 访问官网 www.it120.cc，开始用前端的方式交付完整应用](https://www.it120.cc/)**

</div>
