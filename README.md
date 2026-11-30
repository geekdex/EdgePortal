# cf-tunnel (Cloudflare Pages 本地化版)

基于 Cloudflare 官方原生直连与本地页面（`pages/`），管理后台版本与提交日志仅关联 `geekdex/cf-tunnel`（`main` 分支）。

---

## 域名与部署建议

- **推荐部署方式：Cloudflare Pages**（自动分配免费的 `*.pages.dev` 域名，如 `https://your-project.pages.dev`）。
  - 请**优先使用 Pages（`*.pages.dev`）或绑定自定义域名**，不建议直接使用默认的 `*.workers.dev` 域名（Cloudflare 对部分账号的 `*.workers.dev` 公网路由存在严格限制，容易直接返回 `Error 1101`）。
- **强烈建议绑定自己的域名**：在 Pages 项目后台 **自定义域 (Custom domains)** 中绑定个人二级域名（如 `sub.yourdomain.com`），可获得更稳定的访问与抗封锁能力。

---

## 部署步骤

1. **上传或连接仓库到 Cloudflare Pages**
   - 登录 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Workers 和 Pages** → **创建** → **Pages**。
   - 连接 GitHub 仓库 `geekdex/cf-tunnel`，或将包含 `_worker.js` 与 `pages/` 目录的项目文件夹直接上传部署。
2. **设置环境变量**（项目 **设置** → **环境变量** → **生产环境**）

| 变量名    | 类型       | 是否必须 | 说明                                           |
| :-------- | :--------- | :------: | :--------------------------------------------- |
| `ADMIN`   | Secret     | **必填** | 管理后台登录密码兼订阅密钥                     |
| `UUID`    | Plain text |   可选   | 固定 VLESS UUIDv4（不填则由 `ADMIN` 自动派生） |
| `URL`     | Plain text |   可选   | 推荐填 `1101`（未授权访问返回伪装报错页）      |
| `OFF_LOG` | Plain text |   可选   | 推荐填 `1`（关闭 KV 访问日志写入）             |

3. **绑定 KV 命名空间**
   - 在控制台创建 KV 命名空间后，进入 Pages 项目 **设置** → **绑定**，添加变量名 **`KV`**（必须大写）并重新部署生效。
4. **（推荐）绑定自定义域名**
   - 进入 Pages 项目 **自定义域** → **设置自定义域**，填入你在 Cloudflare 托管的二级域名并激活。

---

## 使用入口

- **管理后台**：`https://你的域名/admin`（使用 `ADMIN` 密码登录）
- **健康度检测**：后台内置 **一键检测**，可实时查看当前网络运营商识别、官方直连延迟与出口机房。
- **节点订阅**：支持 **Clash (YAML)**、**Base64** 与 **通用 VLESS** 订阅链接及本地二维码导入。
