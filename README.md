# ezBookkeeping for TerraMaster TOS 7 (`ezbookkeeping-outkastm`)

**ezBookkeeping** is a lightweight, open-source, self-hosted personal finance and bookkeeping web application built with Go and Vue/TypeScript, featuring mobile & desktop interfaces, PWA support, two-level accounts and categories, multi-currency exchange rates, receipt attachments, and SQLite storage — packaged for TerraMaster OS 7 (TOS 7) NAS systems by **OutkastM**.

---

## Overview & Key Features

- **Personal Bookkeeping & Analytics:** Manage two-level accounts and categories, recurring/scheduled transactions, receipt image attachments, geographic locations, custom chart queries, and financial trend reports.
- **Multi-Currency & Localization:** Full multi-language, multi-timezone, and multi-currency support with optional automatic exchange rate updates and extensive data import/export (CSV, Excel, OFX, QFX, QIF, IIF, MT940, GnuCash, Firefly III, Beancount).
- **Security & Authentication:** Supports two-factor authentication (2FA), OIDC external authentication, login rate limiting, and PIN/WebAuthn application lock.
- **AI & Automation (Optional):** Optional receipt/text recognition, AI chart generation, and Model Context Protocol (MCP) integration when configured by the user.

## First-Time Setup & Login

1. Open **TOS App Center** and install **ezBookkeeping** (`ezbookkeeping-outkastm`).
2. Launch ezBookkeeping from the TOS 7 desktop or navigate to `http://NAS_IP:3270`.
3. On first launch, no default account or password is pre-configured — click **Register** to create your personal account, select your default currency, and begin tracking transactions.
4. On initial startup, the default configuration file is automatically copied to `/conf/ezbookkeeping.ini` inside the app's `DockerAppData` directory so you can customize advanced settings (SMTP, OIDC, AI providers, secret key, or external DB) safely across updates.

## Port, Storage & Permissions

- **WebUI URL:** `http://NAS_IP:3270` (Host port `3270` -> Container port `8080`, HTTP)
- **Container Image:** `mayswind/ezbookkeeping:2.2.0` (multi-arch `linux/amd64` & `linux/arm64`)
- **Persistent Data Mounts:**
  - `/data` -> `/ezbookkeeping/data:rw` (SQLite database `ezbookkeeping.db`)
  - `/storage` -> `/ezbookkeeping/storage:rw` (Uploaded receipt photos, avatars, and attachments)
  - `/conf` -> `/ezbookkeeping/custom_conf:rw` (Persistent `ezbookkeeping.ini`, seeded automatically on first launch)
- **Container User:** Runs natively as unprivileged user `1000:1000` (`PUID=1000`, `PGID=1000`). Ensure the mounted host folders under `DockerAppData` grant read/write permissions to UID/GID `1000:1000`.

---

# Privacy Policy & Open-Source License Notice

## Part 1: Privacy Policy

### 1. Package Maintainer & Build Disclaimer
This TOS 7 Docker Compose package (`ezbookkeeping-outkastm`) is assembled and maintained by **OutkastM** (`https://tmnascommunity.eu`) using the official upstream multi-arch Docker image `mayswind/ezbookkeeping:2.2.0` published by **MaysWind**. The maintainer does not modify the upstream container image, does not operate any backend servers for ezBookkeeping, and does not collect, receive, or have access to any user data.

### 2. Local Data Processing
ezBookkeeping operates locally on your TerraMaster NAS. All accounts, transactions, budgets, categories, receipt attachments, and settings are stored exclusively in the local SQLite database (`/ezbookkeeping/data`) and file storage (`/ezbookkeeping/storage`).

### 3. Third-Party APIs & Network Data Flow

| Endpoint / Interface | Direction | Purpose | Required? |
| --- | --- | --- | --- |
| `http://NAS_IP:3270` (Container port `8080`) | Local LAN Inbound | Local desktop/mobile WebUI, REST API, and TCP health checks | Required (Local only) |
| Configured Exchange Rate Providers | Outbound HTTPS | Optional currency exchange rate updates when enabled in `ezbookkeeping.ini` | Optional (Opt-in) |
| Configured Map Tile Providers (e.g., OpenStreetMap) | Outbound HTTPS | Optional map display when viewing or recording transaction locations | Optional (Opt-in) |
| User-configured SMTP / OIDC / LLM AI Providers | Outbound | Only contacted if explicitly configured by the administrator in `ezbookkeeping.ini` | Optional (Opt-in) |

No advertising SDKs, third-party analytics, or maintainer telemetry are included.

### 4. Data Retention & Deletion
All application data remains strictly on your NAS storage. You may export or delete accounts and transactions inside ezBookkeeping at any time, or permanently remove all data by uninstalling the package and deleting its `DockerAppData` directories (`/data`, `/storage`, `/conf`).

### 5. Security Measures
- Runs strictly as unprivileged non-root user `1000:1000` without `privileged` mode or `host` networking.
- Built-in support for 2FA, login rate limiting, OIDC, and PIN/WebAuthn app lock.
- Database, attachments, and configuration remain isolated inside dedicated persistent mounts.

## Part 2: Upstream Open-Source Software License

ezBookkeeping is free and open-source software licensed under the **MIT License**.

- **Copyright:** Copyright (c) 2020-2026 MaysWind
- **License Text:** <https://github.com/mayswind/ezbookkeeping/blob/main/LICENSE>
- **Source Code:** <https://github.com/mayswind/ezbookkeeping>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files, to deal in the Software without restriction, subject to the conditions of the MIT License. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.

## Part 3: Contact & Support

- **Community Page & Downloads (OutkastM):** <https://tmnascommunity.eu/download/ezbookkeeping-docker>
- **Official Website & Docs:** <https://ezbookkeeping.mayswind.net/>
- **Upstream Project & Issue Tracker:** <https://github.com/mayswind/ezbookkeeping>

---

# 隐私政策与开源软件许可声明（中文版）

## 第一部分：隐私政策

### 1. 打包维护者与免责声明
本 TOS 7 Docker Compose 安装包（`ezbookkeeping-outkastm`）由社区维护者 **OutkastM**（`https://tmnascommunity.eu`）基于上游作者 **MaysWind** 发布的官方多架构镜像 `mayswind/ezbookkeeping:2.2.0` 打包维护。维护者未修改上游容器镜像，不运营任何后台服务器，也不会收集、接收或访问您的任何数据。

### 2. 本地数据处理
ezBookkeeping 完全运行在您的铁威马 TerraMaster NAS 本地环境中。所有账户、记账流水、分类、预算、票据图片附件及配置均仅保存在本地持久化挂载目录（`/ezbookkeeping/data`、`/ezbookkeeping/storage` 与 `/ezbookkeeping/custom_conf`）中。

### 3. 第三方接口与网络数据流向

| 接口 / 地址 | 方向 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `http://NAS_IP:3270`（容器端口 `8080`） | 局域网本地入站 | 本地桌面/移动端 WebUI、API 与 TCP 健康检查 | 必需（仅本地） |
| 汇率数据源接口 | 出站 HTTPS | 仅在 `ezbookkeeping.ini` 中启用自动汇率更新后连接 | 可选（需手动开启） |
| 地图瓦片服务（如 OpenStreetMap） | 出站 HTTPS | 仅在使用交易位置地图功能时按需加载 | 可选（需手动开启） |
| 管理员自行配置的 SMTP / OIDC / AI 大模型接口 | 出站 | 仅在 `ezbookkeeping.ini` 中主动启用并配置后才会连接 | 可选（需手动开启） |

本应用不包含任何广告 SDK、第三方统计分析或维护者遥测组件。

### 4. 数据保留与删除
所有数据均完全由您掌控并保存在您的 NAS 存储中。您可随时在 ezBookkeeping 内导出备份或删除数据，或通过卸载应用并清理其 `DockerAppData` 目录（`/data`、`/storage`、`/conf`）来彻底删除全部数据。

### 5. 安全措施
- 容器严格以非 root 用户 `1000:1000` 运行，不启用 `privileged` 特权模式，不使用 `host` 网络模式。
- 内置双因素认证（2FA）、登录频率限制、OIDC 外部认证及 PIN / WebAuthn 应用锁保护。
- 数据库、附件与配置文件均隔离在持久化挂载目录中。

## 第二部分：上游开源软件许可

ezBookkeeping 为自由开源软件，采用 **MIT 许可证（MIT License）** 发布。

- **版权归属：** Copyright (c) 2020-2026 MaysWind
- **完整许可证文本：** <https://github.com/mayswind/ezbookkeeping/blob/main/LICENSE>
- **上游源代码仓库：** <https://github.com/mayswind/ezbookkeeping>

本软件按“原样”提供，不附带任何明示或暗示的担保，详情请参阅 MIT License 协议条款。

## 第三部分：联系与支持

- **社区下载与支持页面（OutkastM）：** <https://tmnascommunity.eu/download/ezbookkeeping-docker>
- **官方网站与文档：** <https://ezbookkeeping.mayswind.net/>
- **上游项目与问题反馈：** <https://github.com/mayswind/ezbookkeeping>
