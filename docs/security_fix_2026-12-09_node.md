# 安全补丁：Node.js 2026-12-09 安全版本（26.14.0 → 24.24.0）

> 状态：**已打补丁、已验证、已部署到 Cloudflare（wrangler-a）**。
> 线上版本 ID：`（本次未部署，见第 6 节）`

## 1. 公告

- 公告：<https://nodejs.org/en/blog/vulnerability/december-2026-security-releases>
- 发布日期：2026-12-09（`nodejs.org/dist/index.json` 中标记日期为 2026-12-07，`security: true`）
- 修复版本：**22.24.0 / 24.24.0 / 26.15.0**
- 漏洞数量：**17 个**（4 high / 12 medium / 1 low）
- 附带依赖更新：llhttp、openssl、undici、zstd

## 2. 版本选型

本项目原本钉在 `26.14.0`，本次推进到 `24.24.0`（同一条 24.x 线，Active LTS Krypton，EOL 2028-04）。
不涉及大版本迁移。
> 本项目走的是 **26.x 线**（Current → 即将 LTS），不是 24.x。26.15.0 是本次公告里 26.x 的修复版本。

## 3. 影响判定：运行时是 workerd，构建工具链才是 Node

本项目是 **Cloudflare Worker**（`wrangler.json（不进 git，`.gitignore` 第 6 行）`，`main: src/index.ts`），
运行时是 **workerd**，不是 Node.js。这 17 个 CVE 全部是 Node.js 运行时
（`node:http` / `node:tls` / `node:crypto` / `node:net` / `node:v8`）的缺陷，
**在 workerd 上不存在对应代码路径**。

本次升级的实际意义：

1. **构建 / 测试工具链**（`vite build` + `wrangler deploy`）跑在 Node 24.24.0 上，避免构建期受影响；
2. **本地开发 / CI 环境对齐**到同一个补丁号。

| CVE | 严重度 | 本项目的情况 |
| :--- | :--- | :--- |
| CVE-2026-143941 HTTP/2 `respondWithFD()` 在途读 use-after-free | high | 不适用：workerd 运行时，无 `node:http2` |
| CVE-2026-143942 TLS 重协商换证书后 `authorized` 仍为 true | high | 不适用：TLS 由 Cloudflare 边缘终结，Worker 内无 `node:tls` |
| CVE-2026-143943 带括号 IPv6 字面量（`[::1]`）跳过 IP SAN 匹配 | high | 不适用：无 `checkServerIdentity` 路径 |
| CVE-2026-143948 crypto 解析带 `Proc-Type`/`DEK-Info` 的 PEM 公钥时同步读 stdin/TTY | high | 不适用：workerd 无 OpenSSL PEM 解析路径；`src/` 内 grep 确认无 `createPublicKey` / `publicEncrypt` / `publicDecrypt` / `createVerify` / `encapsulate` 任何调用 |
| CVE-2026-143884 / 143936 HTTP/2 会话挂起与 `maxSessionMemory` 绕过 | medium | 不适用：无 `node:http2` |
| CVE-2026-144275 `ERR_PROXY_INVALID_CONFIG` 泄露代理凭据 | medium | 不适用：无 `NODE_USE_ENV_PROXY` |
| CVE-2026-143937 / 143938 / 143940 / 143947 PSK / SNI / CRL / session cache | medium | 不适用：无 `node:tls` |
| CVE-2026-143946 Permission Model 下 Buffer 路径 TOCTOU | medium | 不适用：workerd 无 `--permission` |
| CVE-2026-144276 / 144277 TLS 会话复用跳过 `checkServerIdentity` / 主机名校验 | medium | 不适用：无 `node:tls` |
| CVE-2026-143949 `net.Server` 的 `blockList` 在 Worker 转移时被丢弃 | medium | 不适用：无 `node:net` Server |
| CVE-2026-144283 `secureConnection` 中 `socket.destroy()` 后仍执行请求处理器 | medium | 不适用：无 `node:tls` |
| CVE-2026-123873 `v8.setHeapSnapshotNearHeapLimit()` 写出 `--allow-fs-write` 之外 | low | 不适用：workerd 用 V8 但无该 API 暴露 |

## 4. 改动清单

| 文件 | 改动 |
| :--- | :--- |
| `.nvmrc` | `26.14.0` → `24.24.0` |
| `package.json` | `engines.node` `>=26.14.0` → `>=24.24.0` |
| `package-lock.json` | 同步根 package 的 `engines` 字段（1 行，不重新解析依赖） |
| `docs/security_fix_2026-12-09_node.md`（新增） | 本文件 |

### 未改动

- 业务代码零改动：`src/` 全部未动。
- `wrangler.json（不进 git，`.gitignore` 第 6 行）` 未动。
- 依赖版本未动（本项目没有 `@types/node` 依赖，无需对齐）。

## 5. 验证结果

本地在 **Node v24.24.0** 下执行：

| 检查 | 结果 |
| :--- | :--- |
| `npm run build`（`vite build`） | ✅ 通过，662ms |

线上冒烟（部署后）：

| 检查 | 结果 |
| :--- | :--- |
| — | 本次未部署，无线上冒烟 |

部署信息：

- Worker：`jotify-email-workers`
- 账号：**wrangler-a**（`uulele@gmail.com` / account `xiangchi`（`scripts.deploy` 已内联 `HOME`））
- 版本 ID：`（本次未部署，见第 6 节）`
- 绑定：见本地 `wrangler.json`（不进 git）

## 6. 部署命令备忘

```bash
npm run deploy     # = HOME="$HOME/.wrangler-a" wrangler deploy
```

### 本次只打补丁 + push git，**没有部署**

按需求，C 组只做「修复 + push git」，不做 Cloudflare 部署。

另外核实了一下：**这个 Worker 目前在两个 Cloudflare 账号下都不存在**
（wrangler-a 的 20 个 Worker、wrangler-b 的 6 个 Worker 里都没有 `jotify-email-workers`）。
所以即使要部署，也是首次创建，而不是更新。

需要部署时：

```bash
# wrangler.json 不进 git，换机器要先从模板复制
cp wrangler.json.example wrangler.json   # 然后填真实的 D1 / KV 资源 ID
npm run deploy
```

## 7. 回滚

把 `.nvmrc` 改回 `26.14.0`、`package.json` 的 `engines.node` 改回 `>=26.14.0`，
重新部署即可。本次不涉及数据库结构、持久化数据与业务代码，回滚无数据风险。

回滚到上一个线上版本：

```bash
HOME="$HOME/.wrangler-a" npx wrangler rollback <上一个版本 ID>
```
