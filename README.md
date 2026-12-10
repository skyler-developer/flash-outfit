# 闪搭

**按距离找到一起做某件事的人。**

闪搭是一个微信小程序：发布一条「找搭子」请求，附近的人申请加入，发布者审批后成组、交换联系方式。核心是「闪」——轻量、即时、低承诺，不做重流程组局，也不做站内 IM。

> 定位是兴趣活动搭伴工具，不是交友或相亲产品。

## 核心流程

```text
发布者：发布请求 → 首页请求流 → 浏览者查看详情 → 申请加入 + 留言 → 发布者审批
                                                              ├─ 通过 → 成组，互见微信号
                                                              └─ 拒绝 → 通知申请人
```

1. 微信静默登录，完善性别、出生年份、兴趣标签和微信号。
2. 发布者填写活动类型、时间、目的地、人数上限和伙伴偏好，发布请求。
3. 首页按距离展示附近的招募中请求，支持活动类型、时间、距离筛选。
4. 浏览者提交申请并附一句留言；发布者逐个同意或拒绝。
5. 申请通过后成组，双方在「我的申请 / 申请管理」中互见微信号。

## 功能

| 模块 | 说明 |
| --- | --- |
| 登录与资料 | `wx.login` 静默登录，头像昵称、性别、出生年份、兴趣标签、微信号 |
| 首页 | LBS 距离排序、活动类型 / 时间 / 距离筛选、下拉刷新、触底分页；拒绝定位时降级为选择城市 |
| 发布 | 活动类型、时间、目的地、人数上限、自动结束招募、图片上传、逆地理编码 |
| 详情与申请 | 图片轮播、发起人资料、伙伴偏好、申请留言（不超过 100 字） |
| 请求管理 | 发布者查看申请人、同意 / 拒绝、修改 / 删除请求、结束招募 |
| 我的申请 | 申请状态跟踪；通过后展示发布者微信号并支持复制 |
| 通知中心 | 新申请、审批结果、请求结束等通知，带未读红点 |
| 社区公约 | 活动搭伴的社区规范页 |

## 技术栈

| 层 | 技术 |
| --- | --- |
| 小程序 | Taro 4.1.5、React 18、TypeScript、Zustand、Sass、Vite 编译器 |
| 后端 | NestJS 10、TypeORM、JWT、class-validator |
| 数据 | 开发环境 SQLite（零依赖）；生产环境 MySQL 8 |
| 图片存储 | `StorageService` 抽象：本地 `uploads/` 或腾讯云 COS |
| 位置 | Haversine 距离计算；腾讯位置服务逆地理编码（可选） |

## 仓库结构

```text
.
├── src/                  # Taro 小程序
│   ├── pages/            # 首页、发布、详情、消息、我的、申请管理等
│   ├── api/              # 请求封装、401 静默重登
│   ├── stores/           # Zustand 状态
│   ├── components/       # 通用组件
│   └── customTabBar/     # 自定义 TabBar
├── server/               # NestJS 后端
│   ├── src/auth/         # 微信登录、JWT
│   ├── src/requests/     # 请求流
│   ├── src/applications/ # 申请与审批
│   ├── src/notifications/# 通知中心
│   ├── src/upload/       # 图片上传与存储适配
│   └── src/wx/           # code2Session、内容安全
├── docs/
│   ├── requirements.md   # MVP 需求文档
│   └── api-contract.md   # 前后端 API 契约
└── config/               # Taro 构建配置
```

## 本地运行

### 环境要求

- Node.js 20+
- pnpm
- 微信开发者工具

### 1. 启动小程序

```bash
pnpm install
pnpm dev:weapp
```

用微信开发者工具导入仓库根目录，`project.config.json` 已将 `miniprogramRoot` 指向 `dist/`。

默认请求 `http://localhost:3000/api/v1`。真机调试时，手机上的 `localhost` 指向手机自身，需要在 `.env.development` 中改成电脑的局域网 IP，然后重新构建：

```bash
TARO_APP_API_BASE_URL=http://192.168.x.x:3000/api/v1
```

### 2. 启动后端

```bash
cd server
pnpm install
cp .env.example .env
pnpm start:dev
```

默认使用 SQLite，数据库文件为 `server/flash-outfit.sqlite`；服务启动在 `http://localhost:3000/api/v1`。

需要示例数据时，先构建再执行 seed：

```bash
pnpm build
pnpm seed
```

### 3. 配置项

复制 `server/.env.example` 为 `server/.env` 后按需修改：

| 变量 | 作用 |
| --- | --- |
| `WX_APPID` / `WX_SECRET` | 微信小程序登录；留空时使用 mock 登录，便于本地多用户联调 |
| `JWT_SECRET` | JWT 签名密钥，生产环境必须替换 |
| `DB_TYPE` | `sqlite` 或 `mysql`；生产建议 MySQL 8 |
| `DB_SYNCHRONIZE` | 开发可为 `true`；生产应改为 `false`，并自行管理表结构变更 |
| `STORAGE_TYPE` | `local` 或 `cos` |
| `TENCENT_MAP_KEY` | 腾讯位置服务 Key；留空时逆地理编码返回降级结果 |

生产环境还需要配置 HTTPS 备案域名，并在微信公众平台把它加入 request 合法域名。

## API

- Base URL：`http://localhost:3000/api/v1`
- 鉴权：除登录和逆地理编码外，接口携带 `Authorization: Bearer <token>`
- 统一响应：`{ code, message, data }`，`code = 0` 表示成功

完整接口、错误码和数据模型见 [`docs/api-contract.md`](docs/api-contract.md)。

## MVP 边界

- 不做站内 IM、支付、评价体系和滑卡匹配。
- 微信号只在申请通过后互相可见。
- 活动过期后仍可浏览和申请，首页会实时标记「已过期」。
- 当前为 MVP：本地前后端链路已打通；正式上线仍需配置小程序 AppID / Secret、对象存储与备案域名。

## 文档

- [MVP 需求文档](docs/requirements.md)
- [后端 API 契约](docs/api-contract.md)
