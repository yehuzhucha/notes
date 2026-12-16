# 一加 Ace 3 Pro 临时 root → LSPosed 全链路（Cowork 记录）

日期：2026-12-16  
机：OnePlus Ace 3 Pro (PJX110)，Android 15 / ColorOS 15，内核 6.1.118-android14-11-o-g6654e2409645

## 一、症状

GhostKey（CVE-2026-98260）跑完显示「KernelSU ready」，`su -c id` 也能拿到 `uid=0(root) context=u:r:ksu:s0`，但 LSPosed 管理器一直显示**未安装 / 未激活**：

```
znctl status   → failed to connect to server（Zygisk Next 1.5.3 本地版本在）
lspctl status  → cannot connect to LSPosed daemon: Connection refused
ps             → 没有 zygiskd / lspd 进程
```

**按旧经验直接 `setprop ctl.restart zygote` 没用**（连跑两次都不行，zygote64 确实重启了，状态还是连不上）。

## 二、真正的根因（dmesg 实锤）

```
$ su -c "dmesg | grep -i ksud"
[secureguard_new][root_check] ... /data/adb/ksud result execve_block
[secureguard_new][root_check] detect abnormal current_uid not 0 so need kill! (/data/adb/ksud)
KernelSU: ksu fd released
```

ColorOS 的 **secureguard / OPLUS_KEVENT** 专门拦 `/data/adb/ksud` 的执行（只认这个路径，uID 检查不过就 kill）。
结果：内核模块加载了、内核侧 su 能用，但 **KernelSU 用户态（ksud）一次都没跑起来** →
模块的 post-fs-data/services 脚本没执行 → `zygiskd daemon`、`lspd` 都没起 → Zygisk Next 根本不工作 → LSPosed 当然连不上。

**教训：GhostKey 显示「KernelSU ready / ksud daemon already running」不代表 ksud 真在跑；要用 `ps` + `znctl/lspctl` 确认。**

## 三、修复步骤（已验证）

```bash
S=/system/bin/su

# 1. 确认 su 可用
$S -c id                                   # uid=0 context=u:r:ksu:s0

# 2. 绕过 secureguard 的路径拦截：把 ksud 拷到别的路径
$S -c "cp /data/adb/ksud /data/local/tmp/kd && chmod 755 /data/local/tmp/kd"
$S -c "/data/local/tmp/kd --help | head -3"   # 能打印帮助就说明没被杀

# 3. 手工补上 boot 阶段（ksud 本该在开机时做的）
$S -c "setsid /data/local/tmp/kd post-fs-data > /data/local/tmp/pfd.log 2>&1 < /dev/null &"
$S -c "setsid /data/local/tmp/kd services   > /data/local/tmp/svc.log 2>&1 < /dev/null &"

# 4. 确认 daemon 起来了
$S -c "/system/bin/ps -A -o PID,ETIME,NAME | grep -E 'zygiskd|zn-companion|lspd'"
$S -c "znctl status"      # 应能连上：zygote_states:0 inject_state:1 root_status:✅KernelSU
$S -c "lspctl status"     # LSPosed 2.2.2，System server: not connected（正常，还没注入）

# 5. 重启 Zygote（必须用绝对路径，Termux 的 PATH 没有 setprop）
$S -c "/system/bin/setprop ctl.restart zygote"

# 6. 手机黑一下回桌面后（Termux 会被杀，要重开）
$S -c "znctl status"      # zygote_states:2 + inject_state:1  ← 成功
$S -c "lspctl status"     # System server: connected        ← 成功
```

## 四、容易踩的坑

1. `setprop` 在 `su -c` 里直接写会报 `inaccessible or not found` → 用 `/system/bin/setprop`。
2. `setprop ctl.restart zygote` 会杀掉所有 App（包括 Termux），隧道/服务会断，要重开 Termux 再起服务。
3. 服务器端反向隧道：旧的 sshd 会话死而不掉还会占着 18080，新 autossh 因 `ExitOnForwardFailure` 直接退出。  
   处理：`sudo ss -ltnp | grep 18080` 找到占用的 sshd PID → `sudo kill -9 <pid> 旧 [priv]` → 手机再贴
   `autossh -M 0 -f -N -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -o ExitOnForwardFailure=yes -R 18080:localhost:8080 ubuntu@www.ccios.de`。
4. `ksud module list` / `kd post-fs-data` 直接在 shell 里跑可能耗时或卡住 → 用 `setsid ... > log 2>&1 &` 丢后台，再轮询日志。
5. 重启 zygote 之后**不要重启手机**（普通重启临时 root 就没了，要重来 GhostKey）。

## 五、验证成功的标志

```
znctl status → zygote_states:2 / inject_state:1 / root_status:✅KernelSU (32767)
lspctl status → System server: connected
```

之后在 LSPosed Manager 里给模块启用并勾作用域即可（xCam 作用域只勾抖音）。
