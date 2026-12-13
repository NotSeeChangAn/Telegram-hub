# Telegram 多账号管理工具

一款运行于 Windows 10/11 的中文桌面软件，用于统一管理多个 Telegram 账号，
并让多个账号按自定义顺序、间隔与内容在同一个群组中发言。

- 界面：PySide6（Qt）中文 GUI
- Telegram：Telethon（官方 MTProto API，真实登录与真实发送，无任何模拟）
- 存储：SQLite（账号、群组、素材、任务、发送记录、日志）
- 架构：独立后台 asyncio 事件循环 + 工作线程，界面不卡顿，多账号独立运行
- 安全：每账号独立 Session；api_hash 使用 Windows DPAPI 加密保存

> 合规提示：本软件严格遵守 Telegram 平台规则。遇到 FloodWait 限流会如实记录并跳过，
> 不会自动重试绕过限流；内置每日发送上限、发送间隔与内容去重，请勿用于垃圾消息群发。

---

## 一、安装

### 方式 A：一键安装（推荐）

1. 安装 Python 3.10 及以上（建议 3.12/3.13，安装时勾选 *Add python.exe to PATH*）。
2. 双击 `install.bat`：自动创建项目内虚拟环境 `.venv` 并安装依赖。
3. 双击 `run.bat` 启动程序。

### 方式 B：手动安装

```bat
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe main.py
```

### 方式 C：打包为独立 EXE

```bat
build_exe.bat
```

产物位于 `dist\Telegram多账号管理工具\`，把整个文件夹复制到任意 Windows 10/11
电脑即可运行（无需安装 Python）。数据保存在 EXE 同级的 `data\` 目录。

> 可选加速：`pip install cryptg`（C 实现加密，速度更快）；
> 如需代理：`pip install python-socks[asyncio]` 并在代码中配置代理（默认直连）。

---

## 二、首次使用流程

### 1. 获取 API 凭据（设置页）

1. 浏览器打开 <https://my.telegram.org>，用你的 Telegram 手机号登录。
2. 进入 **API development tools**，填写应用信息后获得 `api_id` 与 `api_hash`。
3. 在软件「设置」页填入并保存。`api_hash` 会用 Windows DPAPI 加密后写入
   `data\config.json`，仅当前 Windows 用户可解密。

### 1.5 配置网络代理（国内网络必需）

国内网络通常无法直连 Telegram。在「设置」页下方“网络代理”区域：
勾选「启用代理」，填写本机代理软件实际监听的地址端口——
v2rayN 通常为 `socks5 / 127.0.0.1 / 10808`，Clash 通常为 `socks5 / 127.0.0.1 / 7890`。
**端口必须与代理软件实际监听端口一致**（填错端口会报“无法连接代理”）。
点「测试代理」可实测能否连通 Telegram 服务器，成功后保存设置立即生效。
未配置代理时登录会提示“网络连接失败”。

### 2. 添加并登录账号（账号管理页）

1. 「添加账号」输入国际格式手机号（如 `+8613800138000`）与备注名。
2. 选中账号点「登录 / 继续登录」：
   - 软件向 Telegram 官方请求验证码（验证码可能发到你的 Telegram 客户端或短信）；
   - 输入验证码；若账号开启两步验证，继续输入密码；
   - 登录成功后状态变为「在线」，凭据保存在独立 Session 文件
     `data\sessions\account_<ID>.session`。
3. 支持「重新连接」「刷新状态」「退出登录」（服务端凭据失效）「删除账号」。
4. 网络断开时 Telethon 自动重连，看门狗每 20 秒检测并更新在线状态。

### 3. 准备目标群组（群组管理页）

- 「同步群组列表」：读取账号真实已加入的群组/频道并缓存；
- 「批量加入群组」：粘贴邀请链接（`https://t.me/+xxx` 或 `https://t.me/joinchat/xxx`，
  公开频道可用 `@用户名`），勾选多个账号一键入群；
- 「检查入群状态」：逐账号核实是否仍在群中；
- 创建任务时从这里选择目标群组（同一群组可被多个账号共同作为发言目标）。

### 4. 准备消息内容（消息管理页）

- 素材库支持添加、编辑、删除、批量导入（每行一条，自动去重）。
- 素材列表支持多选（Ctrl 点选 / Shift 连选）与「全选 / 取消全选」按钮，选中多条后可批量删除。
- 随机模式任务会为每个账号随机分配互不相同的素材（同一轮内各账号内容保证不重复），并自动避开该账号近期发过的内容。

### 5. 创建并执行任务（任务管理页）

1. 「新建任务」：
   - 选择目标群组；
   - 勾选参与账号，用「上移/下移」调整发言顺序；
   - 内容模式：**随机素材** 或 **自定义内容**（双击表格“自定义内容”列为每个账号填写不同文案）；
   - 发送间隔：最小/最大值（最大值更大时在区间内随机，避免同时发送）；
   - 重复轮数、内容去重开关。
2. 「启动」后任务按顺序依次发送，每次发送前自动检查：
   - 账号是否已加入目标群组；
   - 是否达到该账号每日发送上限（账号管理数据中的 daily_limit）；
   - 内容是否与该账号近期发送重复。
3. 支持「暂停 / 恢复 / 终止」；进度与实时日志在界面更新。
4. 「发送记录」可按任务、账号筛选，查看成功/失败/跳过及失败原因。

### 6. 日志中心

所有账号与任务的运行记录（信息/警告/错误）实时写入日志页与数据库，可筛选、清空。

---

## 三、目录结构

```
Telegram  hub/
├─ main.py                 程序入口
├─ requirements.txt        依赖清单
├─ install.bat / run.bat / build_exe.bat
├─ TelegramHub.spec        PyInstaller 打包配置
├─ app/
│  ├─ paths.py             路径管理（兼容源码/EXE）
│  ├─ config.py            配置与 DPAPI 凭据加密
│  ├─ db.py                SQLite 数据层
│  ├─ core/
│  │  ├─ tg_manager.py     Telethon 多账号管理（登录/群组/发送/重连）
│  │  ├─ task_engine.py    任务调度引擎（顺序/间隔/暂停/去重/上限）
│  │  ├─ backend.py        后台服务与 Qt 信号桥接
│  │  └─ updater.py        远程更新（GitHub Releases 检查/下载/校验/自替换）
│  └─ ui/                  七个中文页面 + 通用控件 + 更新对话框
├─ tests/
│  ├─ test_db_engine.py    数据层与任务引擎测试
│  ├─ test_gui_smoke.py    GUI 离屏冒烟测试
│  ├─ test_backend_callback.py  后台回调回归测试
│  └─ test_updater.py      远程更新逻辑测试（不联网）
└─ data/（运行后生成）
   ├─ app.db               SQLite 数据库
   ├─ config.json          配置（api_hash 加密）
   ├─ app.log              运行日志文件
   └─ sessions/            每账号独立 Session
```

## 四、运行测试

```bat
.venv\Scripts\python.exe tests\test_db_engine.py
.venv\Scripts\python.exe tests\test_gui_smoke.py
.venv\Scripts\python.exe tests\test_backend_callback.py
.venv\Scripts\python.exe tests\test_updater.py
```

## 五、常见问题

| 现象 | 原因与处理 |
| --- | --- |
| 登录提示网络失败 / 长时间“正在处理” | Telegram 在国内需代理：在「设置」页启用并填写本机代理后重试。v1.0.1 已修复后台回调缺陷导致的忙碌框卡死，并收紧连接超时（约 1 分钟内必有结果或报错） |
| 提示“无法通过代理 127.0.0.1:xxxx 连接” | 填写的端口上没有代理在监听。确认代理软件已开启，端口以其实际本地监听端口为准（v2rayN 常见 10808，Clash 常见 7890），用「测试代理」按钮验证 |
| 触发 FloodWait | Telegram 官方限流。软件会记录需等待的秒数并跳过该次发送，请降低频率、增大间隔 |
| 账号显示“已封禁” | 账号被 Telegram 官方封禁，软件无法也不应绕过，请通过官方渠道申诉 |
| 验证码收不到 | 验证码通常发到已登录的 Telegram 客户端；确认手机号国际格式正确 |
| 随机模式提示“没有可用的不重复内容” | 素材数量不足或均被该账号近期发过，请补充素材 |
| 打包后杀毒误报 | PyInstaller 常见误报，可添加信任；onedir 模式误报率低于单文件 |
| 检查更新提示 403 或无法连接 GitHub | 未认证接口有速率限制，或当前网络访问 GitHub 受阻：稍后重试、开启代理，或设置环境变量 `TGHUB_UPDATE_API` 指向镜像网关 |

## 六、安全与合规

- 每个账号独立 Session 文件，互不冲突；删除账号会同时删除其 Session。
- api_hash 经 Windows DPAPI 加密，仅当前 Windows 用户可解密；Session 文件请妥善保管。
- `flood_sleep_threshold=0`：遇 FloodWait 不自动 sleep 重试，绝不绕过平台限流。
- 内置每日上限、随机间隔、内容去重，降低对群组的打扰；请遵守当地法律与平台条款。

## 七、远程更新（GitHub Releases）

### 1. 准备更新源

1. 在 GitHub 建一个公开仓库（私有仓库需要 token，当前版本不支持）。
2. 发布 Release，Tag 使用 `v1.1.0` 这类格式，程序用它与本地版本比较。
3. 上传安装包：把 `dist\Telegram多账号管理工具\` 整个文件夹压成 zip，
   文件名建议包含 `EXE`（如 `Telegram多账号管理工具_EXE程序.zip`）。
   同一 Release 里也可以放源码包，程序会优先选择含 EXE 的 zip。
4. Release 说明会原样显示在更新对话框里，建议写清改动点。

> 不要把运行中的 `data\` 目录打进安装包。即使打进去，替换时也会排除 `data\`，
> 账号、Session、数据库不会被覆盖。

### 2. 在软件中启用

「设置」页 → “软件更新”：填写 `owner/repo`（如 `yourname/telegram-hub`，
也接受完整仓库链接），按需勾选“启动时自动检查更新”，保存。也可随时点「检查更新」手动触发。

### 3. 更新流程

启动 6 秒后静默检查（仅在发现新版本时弹窗）→ 读取仓库 latest Release →
与本地版本比较 → 弹窗展示版本、体积、发布时间与说明 → 点「立即更新」→
流式下载并显示进度 → 校验 SHA256（Release 提供 digest 时）与 zip 完整性 →
程序退出 → 独立 PowerShell 脚本等待进程结束，用 robocopy 覆盖程序目录
（`/XD data`）→ 自动重新启动 → 清理临时文件。

替换日志写在 `%TEMP%\tghub_update.log`，自动更新失败时可据此排查。

### 4. 限制与注意事项

- 只支持公开仓库；GitHub 未认证接口限速 60 次/小时，正常使用足够。
- 国内访问 GitHub 可能超时：先开代理/VPN，或用环境变量 `TGHUB_UPDATE_API`
  指向可用的 API 镜像网关。
- 程序目录必须可写；放在 `Program Files` 下需以管理员身份运行，建议放在用户目录。
- 杀毒软件可能拦截“退出后替换自身”的行为，必要时添加信任。
- 源码运行模式不做自动替换，只会提示并打开下载页。
- 替换采用覆盖方式，不删除新版本中已不存在的旧文件；跨大版本建议手动重装。