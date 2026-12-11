# AutoEval 身份与权限自测报告

## 一、结论摘要

| 功能项 | 结论 | 主要证据 |
| --- | --- | --- |
| GitHub / GitCode 登录接入 | 通过（GitCode 完成真实账号登录；GitHub 入口与授权重定向实测通过，完整 GitHub 授权本轮未重复执行） | `/auth/providers` 返回两个 provider；两个 `/auth/login/*` 均 302 到真实授权地址并下发绑定回调路径的 state Cookie；用户列表中存在 GitHub、GitCode、用户名三类真实账号 |
| 权限分级管理 | 通过 | 管理员可见「用户管理/平台配置」；普通用户菜单无管理入口，直接访问 `#admin/users` 显示 403；用户表按角色禁用越权操作 |
| 用户管理 | 通过（核心能力）；删除用户、重置密码未实现 | 用户列表/搜索/分页、创建用户名账号、调整角色、停用/恢复（含吊销会话）、审计均可用；删除与重置密码当前无接口 |

## 二、验证环境

- 服务器入口：`https://179.214.2.3/`（HTTPS，自签证书，OAuth 模式）。
- 登录方式：`/api/autoeval/v1/auth/providers` 返回

```json
{"data":[{"provider":"github","display_name":"GitHub"},{"provider":"gitcode","display_name":"GitCode"}]}
```

- 匿名访问 `/api/autoeval/v1/auth/me` → `HTTP 401`（符合 OAuth 模式，未登录不放行）。
- 公开接口 `/api/autoeval/v1/system/capabilities` → `HTTP 200`（系统能力保持公开）。
- 首页 `https://179.214.2.3/` → `HTTP 200`。
- 真实账号（本轮用于验证）：管理员为「用户名+密码」账号（角色 `admin`）；普通用户为 GitCode 账号（角色 `regular`）。

## 三、GitHub / GitCode 登录接入

### 3.1 后端实现事实

- 路由前缀 `/api/autoeval/v1/auth`，端点包括：

  - `POST /password`（用户名密码登录，非 local 模式；连续失败 8 次锁定 5 分钟）
  - `GET /providers`（返回已启用且凭据齐全的 provider）
  - `GET /login/{provider}`（生成一次性 state，写库并下发 `ae_oauth_state` Cookie）
  - `GET /callback/{provider}`（校验 state → 原子消费 → 过期判断 → 拉取资料 → 按 `provider + provider_uid` 建/复用用户 → 建会话 Cookie）
  - `POST /logout`（吊销会话）、`GET /me`（当前用户）
- Provider 实现：`GitHubProvider`（`scope=read:user user:email`）、`GitCodeProvider`（`scope=all_user`、`prompt=consent`、表单编码换取 token）。
- `available_providers` 仅在「已启用且 client id/secret 齐全」时暴露，否则对应入口 404。

### 3.2 真实服务器实测

两个登录入口的 HTTP 实测（保留关键响应头）：

- `GET /api/autoeval/v1/auth/login/github` → `302`

  - `location: https://github.com/login/oauth/authorize?client_id=Ov23li4...&redirect_uri=...%2Fauth%2Fcallback%2Fgithub&response_type=code&state=...&scope=read%3Auser+user%3Aemail`
  - `set-cookie: ae_oauth_state=...; HttpOnly; Max-Age=300; Path=/api/autoeval/v1/auth/callback; SameSite=lax; Secure`
- `GET /api/autoeval/v1/auth/login/gitcode` → `302`

  - `location: https://gitcode.com/oauth/authorize?client_id=afae1fd8...&redirect_uri=...%2Fauth%2Fcallback%2Fgitcode&response_type=code&state=...&scope=all_user&prompt=consent`
  - `set-cookie: ae_oauth_state=...; HttpOnly; Max-Age=300; Path=/api/autoeval/v1/auth/callback; SameSite=lax; Secure`

说明：两个 provider 的 `client_id` 均已配置，state 为一次性且绑定到回调路径；Cookie 带 `HttpOnly`、`Secure`、`SameSite=lax`，路径限定在回调端点。

### 3.3 页面与真实登录

- 登录页 `#login`（`登录工作空间`）渲染：

  - 用户名/密码表单
  - `GitHub`、`GitCode` 两个 OAuth 入口，均指向对应 `.../auth/login/{provider}`，可点击。

<img width="2560" height="1393" alt="image" src="https://github.com/user-attachments/assets/23ec9841-a146-41d2-9674-286f21460bb1" />


*图 1　登录页：用户名/密码表单，以及 GitHub、GitCode 两个 OAuth 入口。*

- 本轮真实登录结果：

  - **用户名+密码（管理员）**：登录成功进入控制台，`/me` 显示角色「管理员」。
  - **GitCode（普通用户）**：完成 OAuth 授权，成功进入控制台，页面显示昵称「林中书」。

<img width="2560" height="1389" alt="image" src="https://github.com/user-attachments/assets/67df47d5-7f07-4645-ab05-669f2bca3b40" />

  - **GitHub（普通用户）**：完成 OAuth 授权，成功进入控制台，页面显示昵称「Linzhongshui」。

<img width="2557" height="1392" alt="image" src="https://github.com/user-attachments/assets/46f02601-3bb3-4c06-ada0-a90e5999c8ab" />

### 3.4 安全要点（实现与测试覆盖）

- state 一次性、原子消费，不可复用；过期（5 分钟）回调用 `expired` 终结且不建会话。
- 回调必须携带发起登录同一浏览器的 state Cookie，跨浏览器/不匹配 → `invalid_state`，不发放 `ae_session`。
- state 绑定发起时的 provider，无法跨 provider 使用。
- 生产配置校验：禁止 `local` 模式；至少一个 provider 凭据齐全；要求 HTTPS 且回调与前端同主机名；Secure Cookie 无法在纯 HTTP 前端携带时拒绝启动。

## 四、权限分级管理

### 4.1 角色模型与守卫

- 角色：`superadmin`（超级管理员）、`admin`（管理员）、`regular`（普通用户）。
- 后端守卫（装配层统一挂载）：

  - `require_user`：无有效会话 → `401`。
  - `require_admin`：非管理员/超管 → `403`（管理路由自带）。
  - `require_superadmin`：非超管 → `403`。
  - `local` 模式在开发环境视为 `superadmin`，生产禁用。
- 前端菜单：`admin`/`superadmin` 才显示「用户管理」「平台配置」「数据工作台」；`regular` 不渲染这些入口。

### 4.2 真实服务器实测

- 管理员登录后侧栏出现：`用户管理`、`平台配置`（另含数据工作台），用户名旁显示「管理员」。

<img width="1496" height="867" alt="image" src="https://github.com/user-attachments/assets/74dba622-7529-4088-b6b7-985ca68c355c" />

*图 2　管理员控制台，侧栏出现「数据工作台 / 用户管理 / 平台配置」，右上显示角色「管理员」。*

- 普通用户（GitCode「林中书」）登录后侧栏仅有：`首页 / 控制台 / 测评配置 / 任务管理 / 报告管理 / 测评榜单`，**无**任何管理入口。

<img width="1496" height="867" alt="image" src="https://github.com/user-attachments/assets/253a2c79-5003-4418-a815-7b9f0b46f54f" />

*图 3　普通用户（GitCode「林中书」）控制台，侧栏无「数据工作台 / 用户管理 / 平台配置」。*

- 普通用户直接访问 `https://179.214.2.3/#admin/users`：页面显示 `403 · 无权访问该页面 … 仅管理员可执行 … 返回控制台`，且不渲染用户表。

<img width="1496" height="867" alt="image" src="https://github.com/user-attachments/assets/baf29f2a-67d0-4eb5-ab2b-2f10690c14dd" />

*图 4　普通用户直接访问 `#admin/users`，页面显示「403 · 无权访问」。*

- 「平台配置」同样仅管理员可见。

<img width="1481" height="905" alt="image" src="https://github.com/user-attachments/assets/b1b4557d-16a3-40eb-964d-7209aa2cc307" />

*图 5　「平台配置」页，仅管理员可进入。*

### 4.3 管理端操作级权限（真实渲染）

以管理员身份打开用户管理页，用户表按角色控制操作：

- `autoeval-admin-11839e`（管理员本人）与 `Lauren Chen`（超级管理员）行的「停用」按钮为 **禁用**。
- 普通用户行（GitCode）的「停用」按钮 **可用**。
- 角色下拉：管理员不能调整他人角色（仅超管可调）；管理员唯一例外是把自己降级为普通用户。

后端对应规则（均已由测试覆盖）：

- 角色调整仅超级管理员；管理员可自我降级，但不能提拔他人、不能动其他管理员/超管。
- 停用/恢复：管理员只能处置普通用户，不能停用管理员或超管；仅超管可处置管理员/超管。
- 停用即吊销该用户全部会话（立即失效）；「最后一位有效超级管理员」不可降级/停用（并发下用 `SELECT … FOR UPDATE` 串行化）。
- AiClusterHub 透传账号固定为 `regular`，不可提升角色、不计入有效超管。

### 4.4 角色停用与恢复

- **接口**：`PATCH /api/autoeval/v1/admin/users/{user_id}`，请求体 `{"suspended": true|false}`。停用写入 `suspended_at`，恢复将 `suspended_at` 置空。
- **停用的效果**：

  - 立即吊销该用户的全部会话（`DELETE … user_session … RETURNING`），已登录会话当场失效；下一次请求 `/me` 返回 `401`（会话失效 → 前端回到登录页）。
  - 会话守卫在解析身份时对 `suspended_at` 非空的账号直接拒绝，即使旧会话 ID 仍存在也无法通过。
  - 被停用账号无法再次登录：OAuth/密码登录在建立会话前校验停用状态。
- **权限约束**：

  - 管理员只能停用/恢复「普通用户(`regular`)」，不能停用管理员或超级管理员。
  - 仅超级管理员可停用/恢复管理员与超级管理员。
  - 停用后状态列显示「停用」，恢复后显示「正常」。

<img width="2560" height="1392" alt="image" src="https://github.com/user-attachments/assets/e3974de7-e4cf-4503-9e5d-5c1933fc2d59" />

- **最后一位有效超管保护**：停用超级管理员前，校验必须存在另一位未停用的超级管理员，否则返回 `409「最后一个有效超级管理员不可停用」`；并发请求通过对 `active_superadmins` 的 `SELECT … FOR UPDATE`（按 id 排序）串行化，避免竞态绕过。
- **审计**：停用/恢复写入 `audit_event`，记录操作者、目标用户、`suspended.to` 与本次吊销的会话数 `revoked_sessions`，可在审计查询接口追溯。
- **恢复**：将 `suspended_at` 置空后账号恢复，用户需重新登录（不自动发放新会话）。
- **前端表现**：用户表每行的「停用/恢复」按钮按角色可用性控制（管理员行、超管行按钮禁用，普通用户行可用，见 4.3 与图 6）。
- **自动化覆盖**：`backend/tests/test_admin_roles.py` 覆盖停用吊销会话、恢复、越权 403 与最后超管保护；本轮 42 条回归全部通过。

<img width="2559" height="1390" alt="image" src="https://github.com/user-attachments/assets/6a1a2080-3dc8-4298-8770-e74e48d90dbf" />

<img width="2560" height="1391" alt="image" src="https://github.com/user-attachments/assets/1784e186-089e-4141-9eee-99fa5f8b3a6c" />

<img width="2560" height="1390" alt="image" src="https://github.com/user-attachments/assets/7e7841ce-e3f2-4713-9de8-b34e6e4c3525" />

## 五、用户管理

### 5.1 已实现能力

- 列表/搜索/分页：`GET /admin/users`（按登录名、昵称、邮箱模糊搜索；`offset/limit`；`limit≤200`）。
- 创建用户名账号：`POST /admin/users`（角色固定 `regular`；密码经哈希存储；重名 409）。
- 更新：`PATCH /admin/users/{id}` 调整角色、停用/恢复；停用吊销全部会话；变更写审计。
- 平台配置读写：`GET/PUT /admin/config`（预算开关、Langfuse 链接等平台级配置，保存后生效）。
- 审计：所有变更以操作者身份写入 `audit_event`。

### 5.2 真实服务器实测（只读观察）

以管理员身份打开「用户管理」，共 **5 位用户**，列含用户、来源、邮箱、角色、状态、注册时间、操作：

| 用户 | 来源 | 角色 | 状态 |
| --- | --- | --- | --- |
| 林中书（@lj3220251504） | GitCode | regular | 正常 |
| Lauren48（@Lauren48） | GitCode | regular | 正常 |
| autoeval-admin-11839e（@autoeval-admin-11839e） | 用户名 | admin | 正常 |
| Lauren Chen（@llauren48） | GitHub | superadmin | 正常 |
| Linjian（@Linzhongshui） | GitHub | regular | 正常 |

页面含「按登录名/昵称/邮箱搜索」框、「创建用户名账号」按钮，并显示「共 5 位用户」。三类来源账号并存，直接证明 GitHub、GitCode、用户名密码三种接入都真实产生了用户记录。

<img width="2560" height="1312" alt="image" src="https://github.com/user-attachments/assets/0074d048-0813-4b16-9dd2-5c15e9a16bb6" />

*图 6　用户管理页列出 5 位真实用户（GitCode / GitHub / 用户名），含搜索框、「创建用户名账号」入口，以及按角色控制的操作列。*

### 5.3 已知限制（未实现，需如实标注）

- **删除用户**：当前无删除接口/入口，用户不可被删除。
- **重置密码**：当前无重置密码接口/入口；密码账号的密码无法在平台内重置。
- 用户名账号创建后角色固定为 `regular`，需由超管后续调整角色。

## 六、自动化回归

环境：真实 PostgreSQL 16（独立测试库 `autoeval_selftest`，`alembic upgrade head` 至 `0054_execution_outcome`），`AE_INFRA_TEST=1` + `AE_INFRA_DATABASE_URL`。

执行：

```bash
cd backend
AE_INFRA_TEST=1 AE_INFRA_DATABASE_URL=postgresql+asyncpg://autoeval:***@127.0.0.1:5432/autoeval_selftest \
  uv run pytest -q tests/test_identity_auth.py tests/test_admin_roles.py
```

结果：**42 passed**（`test_identity_auth.py` 32 + `test_admin_roles.py` 10），0 失败、0 跳过。未提供测试库时仅 23 passed、19 skipped（依赖 DB 的用例跳过），因此须以上述带库结果为准。

覆盖要点：

- 身份与登录：CSV 配置解析、生产配置校验（禁 local / HTTPS / 同主机名 / 凭据齐全）、GitHub/GitCode 授权 URL、token 交换与资料回退、providers 过滤与未知 provider 404、回调友好错误码、state 同浏览器防护、state 过期/复用/跨 provider 拒绝、跨端口 Cookie 共享、logout 吊销与失败回滚、`/me`（local / 未登录 401 / 会话失效 `SESSION_INVALID` / 匿名）、业务接口需会话、轮次白名单引导（admin/superadmin，且仅首次创建时生效）。
- 权限守卫：匿名/普通/管理员对报告与审计接口的 401/403/200。
- 用户管理：普通用户访问管理接口 403、创建密码账号与会话生命周期、列表搜索分页、角色变更需超管、停用吊销会话与恢复、平台配置读写与启动覆盖、生产维护接口受限。

## 七、附：证据获取命令（可复现）

```bash
# provider 列表
curl -sk https://179.214.2.3/api/autoeval/v1/auth/providers

# 匿名 /me（预期 401）
curl -sk -o /dev/null -w "%{http_code}\n" https://179.214.2.3/api/autoeval/v1/auth/me

# 两个登录入口的授权跳转与 state Cookie（预期 302 + ae_oauth_state）
curl -sk -o /dev/null -D - https://179.214.2.3/api/autoeval/v1/auth/login/github
curl -sk -o /dev/null -D - https://179.214.2.3/api/autoeval/v1/auth/login/gitcode
```