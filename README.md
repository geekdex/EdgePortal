# EdgePortal (Cloudflare Pages 原生精简版)

基于 Cloudflare Pages + Workers KV 构建的轻量节点管理与订阅系统，**零第三方订阅后端与外部 CIDR 仓库依赖**，界面采用淡蓝白色 / 暗色双主题。

---

## 核心特性

1. **零第三方依赖的运营商自动优选**
   - 通过 Cloudflare 原生 `request.cf` 识别访客运营商（电信 / 联通 / 移动 / 通用）。
   - 优先使用内置运营商精选节点池，不足部分通过 Cloudflare 官方 `https://www.cloudflare.com/ips-v4`（边缘缓存）及内置官方 CIDR 兜底生成。
   - **单条优选节点**：支持后台直接切换轮换当前网络优选节点并生成二维码。
   - **多格式订阅**：内置生成 VLESS、Base64、Clash (YAML) 与 SingBox 配置，无需任何外部订阅转换服务。
2. **独立优选 IP 导入（互不覆盖）**
   - 支持直接拖拽或选择导入 `cfdata-results_*.txt`（标准 `IP:端口#备注` 格式），支持覆盖与追加去重。
   - 导入的节点保存在 KV（`ADD.txt`）中，通过独立的 **自适应订阅链接（`?custom=1`）** 下发，**不会覆盖**默认的运营商自动优选订阅。
3. **安全伪装**
   - 支持 `URL = "1101"` 返回伪造 Cloudflare Error 1101 页面、`nginx` 默认页或反向代理伪装站。

---

## 部署步骤

> **注意**：本项目请部署到 **Cloudflare Pages**（使用 `*.pages.dev` 域名，通过 `wrangler pages deploy` 发布），**不要**部署为独立的 Cloudflare Workers（`*.workers.dev`）。

### 方式一：Cloudflare Pages 控制台部署
1. 上传包含 `_worker.js` 与 `pages/` 目录的项目到 **Workers 和 Pages → Pages**（或连接你的仓库）。
2. 在 **设置 → 环境变量（生产环境）** 中配置：

| 变量名    | 类型       | 是否必须 | 说明                                           |
| :-------- | :--------- | :------: | :--------------------------------------------- |
| `ADMIN`   | Secret     | **必填** | 管理后台登录密码兼订阅密钥                     |
| `UUID`    | Plain text |   可选   | 固定 VLESS UUIDv4（不填则由 `ADMIN` 自动派生） |
| `URL`     | Plain text |   可选   | 推荐填 `1101`（未授权访问返回伪装报错页）      |
| `OFF_LOG` | Plain text |   可选   | 推荐填 `1`（关闭 KV 访问日志写入）             |

3. 在 **设置 → 绑定** 中创建并绑定 KV 命名空间，变量名必须为 **`KV`**。
4. （推荐）在 **自定义域** 中绑定自己的二级域名。

### 方式二：Wrangler CLI 部署
```bash
# 1. 登录 Cloudflare
npx wrangler login

# 2. 创建 KV 与 Pages 项目（项目名建议中性命名，如 edge-portal）
npx wrangler kv namespace create edge-portal-kv
npx wrangler pages project create edge-portal --production-branch main

# 3. 复制配置模板并填入上一步得到的 KV ID
cp wrangler.toml.example wrangler.toml

# 4. 设置管理员密码（Secret）
npx wrangler pages secret put ADMIN --project-name=edge-portal

# 5. 发布（.assetsignore 会自动排除敏感与无关文件）
npx wrangler pages deploy . --project-name=edge-portal --branch=main
```

---

## 使用说明

- **管理后台**：`https://你的域名/admin`（使用 `ADMIN` 密码登录）
- **当前网络信息**：实时检测国内出口、国外出口、Cloudflare 边缘回源及墙外连通性与延迟。
- **获取节点链接**：提供当前网络自动优选的单条节点、自适应订阅、Base64、Clash 与 SingBox 订阅及二维码。
- **优选节点 IP 导入**：导入本地测速结果文件后，使用「导入节点专属订阅（自适应格式）」即可在各客户端按需拉取。
