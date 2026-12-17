# 临时 root 一键 App（rootbox）+ 续火花网页版 — 2026-12-17

设备：一加 Ace 3 Pro（PJX110，ColorOS 15 / Android 15，内核 `6.1.118-android14-11-o-g6654e2409645`）

---

## 一、rootbox：一键临时 root + 修复 LSPosed

仓库：[yehuzhucha/rootbox](https://github.com/yehuzhucha/rootbox)（私有），Release `v0.1.6` 带 APK。

### 它干什么

一个按钮，通过 **Shizuku（uid 2000）** 驱动现成的 **GhostKey**（com.GhostKey.app，CVE-2026-98260）提权，
拿到 `su` 后自动跑 LSPosed 修复四步，并在 zygote 重启后自动把相机服务修好。

```
0. 检查 Shizuku 在线 + 授权（不在就引导打开 Shizuku → 无线调试启动）
1. am start -n com.GhostKey.app/com.GhostKey.app.ui.MainActivity
2. uiautomator dump → 找 clickable=true 且文字 ≤14 字、含 提权/开始/执行/一键/运行 的节点
   → input tap 中心坐标（点一次，等 300 秒，不重复点）
3. 每 4 秒 su -c id，直到 uid=0
4. cp /data/adb/ksud /data/local/tmp/kd; chmod 755 kd
   setsid kd post-fs-data  →  sleep 6
   setsid kd services     →  sleep 4
   （重启前预置延时任务：sleep 25 后 setprop ctl.restart vendor.camera-provider；sleep 4; ctl.restart cameraserver）
   /system/bin/setprop ctl.restart zygote
5. 重新打开 rootbox → 自动 znctl/lspctl 检查结果（相机若 0 设备自动修）
```

### 踩过的坑（全部实测）

| 现象 | 根因 / 处理 |
|---|---|
| `✘ 没装 GhostKey` 但实际装了 | Android 11+ 包可见性 → manifest 加 `<queries><package com.GhostKey.app/></queries>` |
| 顶部标题/绿色状态/「一键」按钮看不到，只从「打开 Shizuku」开始 | targetSdk 35 在 Android 15 强制 edge-to-edge，内容画到 ActionBar 底下 → targetSdk 改 34 |
| rootbox 日志「点按钮『本工具利用 CVE-2026-98260 …』(540,899)」然后等 300 秒没 root | 点了说明文字不是按钮 → 只接受 `clickable=true` 短文本节点；找不到按钮打印可点节点 |
| GhostKey 跑一半失败 | 之前 0.1.4 等 20 秒就再点一次 → 打断了 5 分钟的流水线；改成一次点完等 300 秒 |
| GhostKey 日志 `exploit finished code=4`（rootd not ready in time） | 竞态超时，正常失败；重启后再试 |
| GhostKey 日志 `code=8`（previous round left native process(es) […]，they still pin the pages） | 上一轮失败残留 native 进程钉住已释放页；杀进程会 kernel panic → **必须重启手机** |
| zygote 重启后相机 App 打不开 | `dumpsys media.camera` → `Number of camera devices: 0`；`setprop ctl.restart vendor.camera-provider` + `ctl.restart cameraserver` 恢复（延时任务自动做） |
| zygote 重启把 Termux/隧道杀断 | 服务器旧 sshd 还占 18080 → 服务器 `ss -ltnp | grep 18080` 找 PID `kill -9`，手机再贴 autossh |

### GhostKey 日志判读

```
[calib_a] KASLR slide = 0x...             ✓ 阶段 1 过
[calib_b] linear map base = ...            ✓ 阶段 2 过
injection started ... waiting for rootd    → 等它（最多 5 分钟）
error: rootd not ready in time, code=4     ✗ 失败（重启再试）
previous round left native process(es)    ✗ 必须先重启（code=8）
```

### 成功标准（与 12-16 结论一致）

```
su -c id                     → uid=0(root) context=u:r:ksu:s0
znctl status                 → inject_state:1, root_status:✅KernelSU (32767)
lspctl status                → System server: connected
```

---

## 二、续火花：从 HTTP 直连 → 网页版（Termux 常驻浏览器）

**背景**：HTTP 直连（18721）被限流（`unexepcted session length`，每轮仅前 2 个成功）；
网页版用 cookie 直连服务器 IP（美国）被风控踢。最后在**手机 Termux 用家宽 IPv6** 把网页版方案跑通。

### 架构（文件在手机 `~/spark-http/`）

```
webd.py      常驻 headless Chromium + Selenium，127.0.0.1:18722
             /status  会话数/是否登录
             /qr      登录二维码 PNG(base64)
             /send    POST {text,names,gap} 逐个「搜索→发消息→insertText→点发布」
             /login /eval /cookies /restart
qrloop.py    每 10 秒：取 /qr 写 /sdcard/DCIM/xcam_qr.png；已登录时自动 dec2.py 存 cookie
dec2.py      从 Chrome Cookies SQLite 解密（v10，key=PBKDF2('peanuts','saltysalt',1,16)）→ cookies_full.json
autostart.sh 端口 18722 没监听就拉起 webd.py（Termux 打开即恢复）
console.py   8898 面板 /api/run → spark_run() → 18722 /send (text="[续火花吧]")
```

### 关键经验

1. **二维码登录**：扫码后**不能 reload 页面**（会把已扫状态弄丢）；过期点页面自带「点击刷新」。
   页面出现「身份验证 / 短信已发送 / 是否保存登录信息」时完全不碰页面。
2. **登录保持**：持久 profile `.chrome-daemon` + `cookies_full.json`（手机 + 服务器两份）。
   浏览器重启/手机重启后用 cookie 注入恢复（实测 items:13，不用再扫码）。
3. **发送间隔 15 秒**（太快会被抖音风控踢）；发完 session 仍在。
4. **指纹**：UA Windows Chrome 130、platform Win32、lang zh-CN、timezone Asia/Shanghai（CDP 覆盖）、
   抹掉 navigator.webdriver、--disable-blink-features=AutomationControlled。
5. **文字**：`[续火花吧]` 在面板里传 `{"text":"[续火花吧]"}`；「续火花」会被替换成火苗表情。
6. 发送结果以「火花天数 +1」和 App 里实际看到为准；接口回 ok ≠ 送达。
7. GitHub 参考实现（DouYinSparkFlow）用 CloakBrowser（固定指纹种子 + humanize + geoip）；
   我们目前用 Selenium+Chromium+手动补丁，若再被风控可换。

### 验证过的当天结果

```
吴燚 75  桑尼 100  吴君豪 320  怂怂怂🌷 103  庾韬 重燃中 2/3
宋志伟 91  李雨轩 29  土豆牛楠汤  没赤过蚀(群)   刚刚｜续火花
```

---

## 三、ColorOS 安装器替换（放弃）

查到的社区方案（k-ying/coloros-installerx-installer / coloros-installer-forward-shell）
依赖 KernelSU 模块挂载（Hybrid Mount）+ 重启，且要求原版 `OppoPackageInstaller.apk`
与 PLK110 构建时一致（8979504 字节 / sha aeb253…）；
本机是 9113464 字节 / sha 66f51af7…（15.0.16）→ 不适配，临时 root（late-load）也挂不了模块。
试过「禁用 com.android.packageinstaller + 装 InstallerX Revived 26.09」→ 恢复原状（pm enable）。
