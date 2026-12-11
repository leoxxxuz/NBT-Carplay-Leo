# 宝马 F30 NBT 原生 CarPlay 改造全记录

> 本文件记录一台 2014 年 F30 328i 从「原厂 NBT 主机」到「原生有线 CarPlay / Android Auto」的完整过程：
> 判断依据、踩过的坑、每一步的验证方法、最终目录里每个文件是干什么的。
>
> **技术来源**：车载插件来自开源项目 valinet/nbt-aacp（GPL-3.0）。本文是使用记录，不包含、不分发上游代码与二进制。出处、许可证与引用边界见**第十节**。
>
> 整理时间：2026-12-11

---

## 一、结论先行

| 项 | 状态 |
|---|---|
| 原厂 NBT 能否跑 CarPlay | **能，纯软件，不加硬件。** valinet 的 `nbt-android-auto`（现 `nbt-aacp`）从 2026-11 起已实车可用 |
| 是否需要 HUTOOL | **需要，但只用它一个功能**：生成 NBT 的 SSH 补丁包（`UPDxxxxx.BIN`），把 31 端口临时打开 |
| 是否需要升固件 | **需要。** 补丁绑定固件版本，038 版不吃，必须先升到 039/255 组合 |
| 当前状态 | SSH 已永久开启（22 端口）；CarPlay 插件 12-04 版在车上正常用了两天 |
| 倒车返回 | **已解决（12-11）**：改成 `applicationType="TerminalUI"`(7) 后，PDC 画面关闭时 iDrive 自动回到 CarPlay。PDC 保持期间按键不可用是原厂行为 |
| 入口 | **多媒体 → Apple CarPlay**（列表第 3 项，在「音乐收藏」与「外部设备」之间）。插件注册为音源（f6），所以不占主菜单也有入口，插手机时也会自动弹 |
| 下一步 | 无。编码 `REMOTE_HMI`/`TERMINALUI` 不需要了 |

---

## 二、车辆与主机

| 项 | 值 |
|---|---|
| 车型 | 华晨宝马 F30 328i（短轴） |
| 生产 | 2014 年 6 月，沈阳铁西工厂 |
| 发动机 | N20B20，2.0T，180kW / 245hp |
| VIN | 已隐去（WMI `LBV` = 华晨宝马；第 10 位 `E` = 2014 款；第 11 位 `M` = 沈阳铁西厂） |
| 规格 | 8AA 中国规格 |
| 主机 | **NBT（ID3）**，不是 NBT EVO |
| 原固件 | 媒体 `MN-002.038.015` / 电话 `TN-002.038.015`（无扩展行） |
| 升固件后 | 媒体 `MN-002.039.071` / 电话 `TN-002.039.070` / 扩展 `HN-003.255.080` |

> ⚠️ 本文档可公开，所以 VIN 已隐去。完整 VIN 只用于让卖家生成 FSC 码，给后 7 位就够，别把全码贴到论坛或群里——全码加上 4S 内部关系能查到车主信息和维修记录。

**怎么确认是 NBT 而不是 EVO：**
- iDrive 里 `导航 → 选项 → 设置 → 位置和版本历史`，显示 `NEXT ...` = NBT；`Road Map ...` = EVO
- 主菜单竖排文字列表 = NBT；横向大图标磁贴 = EVO
- SSH 进主机敲 `sysetshell`，回显 `#HW: nbt (HU)` 就是铁证

---

## 三、文件索引

主文件夹：`D:\download\BMW-NBT-CarPlay\`

```
BMW-NBT-CarPlay\
├─ 00_说明文档\                  ← 你正在看的这份
├─ 01_车机固件\
│   ├─ UPD05081.bin              官方 CDN 原版，升级成功用的就是它
│   └─ UPD05074.bin.bak          网盘版，车机拒收（"版本过旧"）
├─ 02_SSH解锁补丁\
│   └─ UPD12345.BIN              HUTOOL 生成，改过名的 NBT SWIP 补丁
├─ 03_HUTOOL\                    不入库，本地保留（付费软件，不公开、不转存、不给渠道）
├─ 04_CarPlay插件安装器\
│   ├─ NBT-Installer-2026.12.09.17-4355f6bc.exe   ★当前推荐
│   ├─ _旧版本\NBT-AndroidAuto-Installer-2026.12.04.13-fbab094a.exe  车上在用
│   └─ _重复副本\NBT-Installer-2026.12.09.exe       与 ★ 同一文件
├─ 05_源码快照\
│   └─ nbt-valinet\              valinet 上游源码（12-04 版对应，仅作离线查阅）
├─ 06_日志备份\                  从车机 `logs/` 拉下来的日志放这里
└─ 07_社媒图文\
    ├─ png\card_01–09.png        9 张 2160×2880 成品图（入库）
    └─ 文案.md                   配文（入库）
```

### 校验值（SHA256）

| 文件 | 大小 | SHA256 |
|---|---|---|
| `UPD05081.bin` | 103,946,240 | `74ed067d6fb7001e65f71f75c54dc1ae39fa09875f47b630d9219839dbb774f3` |
| `UPD05074.bin.bak` | 94,545,920 | `76f14b782f120be03bd4232d31c77eeddc033ce54ef07737203bcd1cf35a6a7a` |
| `UPD12345.BIN` | 10,240 | `7cb83e5524aa8921fa698e1cd21b4bac23c3110324196171866dfa1f6799d711` |
| `NBT-Installer-2026.12.09.17-4355f6bc.exe` | 18,648,427 | `24dc4495bbd05bdcef7e3ca90ce730fab18972e9637f4f3ca265c2fb4d5937c9` |
| `NBT-AndroidAuto-Installer-2026.12.04.13-fbab094a.exe` | 18,583,675 | `38daadcf23baf45ec42b6fc9a81d86933473c0465676023c94c7b48c18f3223c` |

`UPD05074` 的哈希与宝马官方 CDN 上那份**一字节不差**，证明当年下载没问题，只是包不对。

### 入仓规则

**`01`–`06` 六个二进制目录不进 Git**，`.gitignore` 已经写好。原因三条：

1. **版权**：固件、HUTOOL、插件安装器都不是我的东西，推到公开仓库等于侵权
2. **体积**：`UPD05081.bin` 单个 99MB，贴着 GitHub 100MB 硬限制，超了直接拒收
3. **没用**：别人要固件应该自己从 CDN 拿，从别人仓库拖一个来源不明的 bin 才是最危险的做法

仓库里放 `00_说明文档\`、`README.md`、`.gitignore`，加上 `07_社媒图文\png\` 那 9 张成品图与文案。所有二进制留在本地。

（`07_社媒图文\` 里的 `src\`、`assets\`、`build.py`、`*.zip` 也不入库：前三样是生成图的中间件，zip 只是这 9 张图的打包副本，重复占体积。）

> **HUTOOL 单独说一下**：它是这次唯一用到的付费软件，所以处理得更严——目录不入库、压缩包不入库、解压密码和获取渠道**一律不写进文档**。本文只描述它「输入一个 NBT 固件版本、输出一个 `UPDxxxxx.BIN` 补丁包」这件事，等于说明了它干了什么，但没有、也不会提供怎么拿到它。

---

## 四、时间线：踩过的坑，按顺序

### 1. 一开始方向就错了：以为 HUTOOL 能刷 CarPlay

最初的判断是「NBT 硬件不支持 CarPlay，只能加第三方盒子」，甚至断言 HUTOOL 对 NBT 无用。**这两条都是错的。**

- 硬件支持：NBT 是 QNX 6.5 x86，带 NVIDIA 硬件 H.264 解码器、USB Host、Apple 认证芯片，能直接解 1280×480 投屏流
- HUTOOL 有用：它有 `Patching → NBT SSH` 这个功能，专门给 NBT 生成开 SSH 的补丁

**教训：先看开源项目实际跑通的证据，再下判断。**

### 2. 补丁包分析：确认 `SSH.BIN` 是什么

拿到的 `SSH.BIN` 是个 10,240 字节的 tar 容器，拆开是：

```
SWIP_000014AF_002_255_077.xml/423/114  → 符号链接，指向 /var
SWIP_000014AF_002_255_077.xml/423/114/opt/sys/libsrm.so   (4,421 B)
SWIP_000014AF_002_255_077.xml/423/114/opt/sys/srm.cfg     (267 B)
SWIP_000014AF_002_255_077.xml/423/114/opt/sys/empty.so    (0 B)
```

`srm.cfg` 让主机的 SRM 服务把 `/var/opt/sys/libsrm` 当插件加载；`libsrm.so` 里只有两条命令：

```c
/bin/pfctl -d      // 清空 QNX 防火墙规则
/bin/sshd -p 31    // 起 sshd，监听 31 端口
```

**机制**：symlink 穿越把假 `libsrm.so` 写进 `/var` → SRM 加载它 → 关防火墙 + 起 31 端口。
**安全评估**：没有外连、没有下载器、没有硬编码 IP、没有反弹 shell。干净。

**文件名必须改**：车机只认 `UPD` 开头的包名，`SSH.BIN` 不识别。已复制为 `UPD12345.BIN`。

### 3. 31 端口 False：根因不是 U 盘，是固件版本

排查过 U 盘格式（FAT32）、分区表（MBR）、容量（8GB）、根目录干净、插盘顺序、点火档位 —— 全对。
车机报「目前无法进行操作，请稍后再试」，但 31 端口死活不通。

**根因在包 ID 里**：

```
SWIP_000014AF_002_255_077
                └──┬──┘
              MN-002.255.077
```

补丁只匹配运行 `MN-002.255.x` 固件的 NBT（2017 年前后的终版）。车上是 `MN-002.038.015`，差三代。
车机那句"无法操作"不是"执行完报错"，是**版本不匹配，直接拒绝执行**。

### 4. 找固件：官方入口已死，CDN 还活着

- `bmw.com/update` 输 VIN → 已下线，给不出包
- 百度网盘 `UPD05074.bin`（蓝天白云社分享）→ 下到了，但车机报「**USB 设备中的软件版本过旧**」
- 论坛教程都写 05074，因为那些人用的是美版/欧版 VIN，**宝马按 VIN 派包不一样**

**最终解法**：直接扫宝马自家 CDN。

```bash
# 探测某版本是否存在
curl -sI "https://static.bmw.com/content/dam/bmw/staticContent/static_bmw_com/bluetooth/updates/bmw/bin/UPD05081.bin"
```

扫了 `UPD05075`–`UPD05100`，**只有 `UPD05081` 存在**，103,946,240 字节，就是 NBT pre-LCI 的终点版本。

### 5. 升固件结果：只升了一半，但够用

装 `UPD05081.bin` 后：

| 轨 | 升级前 | 升级后 |
|---|---|---|
| 媒体 MN | 038.015 | **039.071** |
| 电话 TN | 038.015 | **039.070** |
| 扩展 HN | （无） | **003.255.080** |

媒体轨只从 038 挪到 039，但**扩展轨直接跳到 255.080**。宝马给中规 pre-LCI 派的就是「039 媒体 + 255 扩展」这条组合线，不是欧版那种全线 255。

关键变化：`255` 这一档出现了，SWIP 校验有放行的可能。

### 6. 重插补丁：31 端口 True

再插 `UPD12345.BIN`，`Test-NetConnection 169.254.199.99 -Port 31` 返回 **True**。补丁执行了。

### 7. 写永久 SSH：`SYS_DEBUG=0x01`

31 是补丁临时起的 sshd，**一重启就死**。必须当场写配置：

```
ssh -p 31 -o HostKeyAlgorithms=+ssh-rsa -o KexAlgorithms=+diffie-hellman-group14-sha1,diffie-hellman-group1-sha1 -o Ciphers=+aes128-cbc,3des-cbc -o MACs=+hmac-sha1 -o PubkeyAuthentication=no -o StrictHostKeyChecking=no root@169.254.199.99
```

密码 `ts&SK412`（`&` 不是 `8`，S、K 大写，输入不回显）。进 `hu-intel:/dev/shmem>` 后：

```
sysetshell
connect
login Diagnose
getk SYS_DEBUG        ← 应为 0x00
setk SYS_DEBUG=0x01
getk SYS_DEBUG        ← 必须变 0x01
store                 ← 必须回 #STORED CHANGE_ID=1
exit
exit
```

实际回显（成功的那次）：

```
#HW: nbt (HU)
VALUE: 0x00  →  VALUE: 0x01   （MODIF 由 SYSCTRL 变为 CLIENT）
#STORED CHANGE_ID=1
```

然后拔 U 盘 → 熄火锁车 → **等满 10 分钟**（QNX 靠正常休眠落盘）→ 通电 →

```
Test-NetConnection 169.254.199.99 -Port 22
TcpTestSucceeded : True
```

**永久 SSH 建立完毕，此后重启一百次 22 端口都在。** HUTOOL 的任务到此结束。

### 8. 装 12-04 版插件：文件全写进去了，菜单不出现

安装器 `2026.12.04.13-fbab094a` 写入 26 个文件，全部成功，网关也存了（`169.254.50.52`）。
重启后菜单找不到。排查过三个方向，**前两个都是错的**：

| 怀疑 | 结论 |
|---|---|
| `NbtAndroidAuto_ALL_Images.zip` 只有 22 字节，空的，导致渲染失败 | **错。** 源码 `make_resources.py` 里就是 `zipfile.ZipFile(...).pass`，故意建空包，图标走 `carplay.oem-icon.png` |
| 文本库只有 10 种语言、没有中文，标题取空 | **错。** 切成英文界面后依然没有菜单 |
| **`applicationType="OnlineServices"`，ConnectedDrive 里只有 Hotline** | **对。** 车上没编码 `REMOTE_HMI` / `TERMINALUI`，iDrive 不加载这类插件 |

### 9. 改成 `VehicleInformation`：菜单出来了

`VehicleInformation` 对应应用 8，入口在「车辆信息」菜单，中规车必带。

```sh
cd /var/opt/hmi/data/rw/Plugins/NbtAndroidAuto
cp NbtAndroidAuto.xml NbtAndroidAuto.xml.orig
sed 's/applicationType="OnlineServices"/applicationType="VehicleInformation"/' NbtAndroidAuto.xml.orig > NbtAndroidAuto.xml
grep -n 'pluginApp applicationType' NbtAndroidAuto.xml
```

改完 35,075 → 35,079 字节（`VehicleInformation` 比 `OnlineServices` 多 4 字符），长按音量旋钮 30 秒重启 HMI → 车辆信息菜单里出现 **CarPlay / Android Auto**。

插 iPhone（扶手箱 USB-A、原装线、保持解锁、点信任），2–3 分钟后出画面。旋钮操作流畅，音乐正常，无爆音、无花屏。**这样用了两天。**

### 10. 遗留问题：倒车后回不去

挂倒挡 → 倒车影像正常 → 挂回 D 挡 → **画面不回 CarPlay**，手动进菜单只看到「设备已连接」状态页，但**音乐还在放**。

**根因（源码级）**：

```c
void holdView(const char* why) {
    app->setProperty(kHoldState, kTuiFullscreenProperty, *on);
    if(!g_pdcActive) unlink(kHidden);   // g_pdcActive 为真时，画面永不解除隐藏
}

if(st==1){ ... g_pdcActive=true; }
else if(st==2){ g_pdcActive=false; ... }   // 只有收到 2 才清零
```

**退出倒挡时如果固件上报的是 `0` 而不是 `2`，`g_pdcActive` 永久卡在 true**，之后每次进 CarPlay 都跳过「解除画面隐藏」，只剩状态页。

`PARKING-RETURN.md` 里作者实测的结论也印证了这是应用类型问题：

| applicationType | 应用号 | 入口 | 倒车画面关闭后 |
|---|---|---|---|
| Multimedia | 1 | 多媒体菜单 | **卡在停车画面**（音源 f6 没有自己的页面） |
| Radio | 2 | 收音机菜单 | 同上 |
| TerminalUI / OnlineServices | 7 | 无入口 / ConnectedDrive | **正常返回**（实车验证过） |
| VehicleInformation | 8 | 车辆信息菜单 | 回原厂车辆信息页，不是我们的画面 |

也就是说：**有入口的类型，返回都是错的。**

### 10.1 12-11 实车验证：为什么是 7，不是 16

12-09 新版默认 `CarSharing`(16)，实车测下来**倒车后永远回不来**。日志把断点写得很清楚：

```
459.587  CDS sensors.PDCStatus = '{"PDCStatus":2}'
459.588  parking assistant off: back to Android Auto
459.620  parking assistant off: waiting for iDrive to bring our page back
465.673  parking assistant off: iDrive did not bring our page back within 6 s
```

`PDCStatus=2` 说明**车机上报正常**，旧版 `g_pdcActive` 卡死的 bug 在这一版已经不存在。插件也确实主动请求「把页面还给我」，是 iDrive 六秒内没响应。

改 `applicationType="TerminalUI"`(7) 之后，同一场景：

| 步骤 | 16（CarSharing） | 7（TerminalUI） |
|---|---|---|
| 挂 R | 倒车影像 | 倒车影像 |
| 挂回 D，原地不动 | 30 秒仍停在摄像头画面 | 仍停在摄像头画面 |
| 按 BACK / MENU | 停在「设备已连接」状态页 | 无反应 |
| 按 MEDIA | 可进目录 | 可进目录 |
| **D 档行驶 5–10 米** | **不回** | **自动回到 CarPlay** |

**根因不是插件，是 PDC 视图的保持窗口。** 倒车影像由 iDrive 的 PDC 应用持有，叠在页面栈最上层，挂出 R 后要等车速过阈值（F 系约 10 km/h）或超时才放手。这期间按键事件被 PDC 层吃掉，BACK/MENU 按不动是原厂行为，不是故障。PDC 一放手，iDrive 会恢复「最后一个画面」——只有声明成 `TerminalUI` 的应用才算一个有画面可恢复的页面，`CarSharing` 没有页面概念，所以永远不回来。

改法（改 `slot-a` 里的描述文件，`manifest` 的 `DescFile` 指向它）：

```sh
cd /var/opt/hmi/data/rw/NbtAndroidAutoRT/slot-a
cp NbtAndroidAuto.xml NbtAndroidAuto.xml.bak-carplay16
sed 's/applicationType="CarSharing"/applicationType="TerminalUI"/' NbtAndroidAuto.xml.bak-carplay16 > NbtAndroidAuto.xml
grep -n 'pluginApp applicationType' NbtAndroidAuto.xml
```

然后长按音量旋钮 30 秒重启 HMI。回滚就是把 `.bak-carplay16` 拷回去。

**入口在哪**：7 不会出现在主菜单里，但也不需要。插件把自己注册成一个音源（`f6`），iDrive 就把它列进 **多媒体** 菜单——实测位置是 `CD/DVD → 音乐收藏 → **Apple CarPlay** → 外部设备 → 音色`，选中的那一项前面带 ✓。插手机时也会自动弹出，两种进法都行。

> 作者注释里「no menu entry anywhere」是 12-06 写的，当时还没走音源注册这条路。12-09 版改了注册方式，注释没同步更新，所以别被那句注释误导——**这台车 12-11 实测，这条注释已经过时**。

### 11. 上游 12-09 新版：换思路，取消菜单

仓库改名 `valinet/nbt-android-auto` → **`valinet/nbt-aacp`**，12-09 发布 `2026.12.09.17-4355f6bc`：

- `applicationType="CarSharing"`（应用 16，车上没有原厂应用占用，不抢页面栈）
- **主菜单没有项**，作者设计是长按 BACK 打开——**实车在 7 下无效**（见 10.1），实际入口在 **多媒体 → Apple CarPlay**
- A/B 双槽：新版装到空闲槽，起不来 2 分钟自动退回旧槽
- 修复无线配对、音量弹窗、6WA 仪表导航、干净关机

**风险已被证实**：XML 注释里作者自己写着 `for application 16 that is still to be tried in the car`。12-11 实车验证的结论是**不行**——16 的倒车返回永远等不到 iDrive 还页，已改用 7（见 10.1）。

---

## 五、技术原理要点

### SSH 解锁链路

```
U盘(UPD12345.BIN) → SWIP 更新器 → 写 /var/opt/sys/libsrm → SRM 加载
  → pfctl -d（关防火墙）+ sshd -p 31（临时端口）
  → sysetshell 写 SYS_DEBUG=0x01 → store 落盘
  → 重启后 sshd 常驻 22 端口
```

### 插件加载链路

```
安装器 → SSH 写两处
  /var/opt/hmi/data/rw/NbtAndroidAutoRT/        后台服务 + 解码器 + 旋钮 + 启动脚本
  /var/opt/hmi/data/rw/Plugins/NbtAndroidAuto/  iDrive 加载的 .so + manifest + XML 描述
启动 → boot.sh → native_service（读 MOST/CCS）+ nbt_decoder + nbt_knob
iDrive HMI 读 manifest → 按 pluginAppConnector(Etch 211) 挂载 → 按 applicationType 决定入口
```

### 音频路径

`nbt-aa-boot.log` 里 `Maintain Bluetooth: off for this boot` = 音频走**蓝牙 iPod 通道**，不走 a2i 直连功放。

- 需要 iPhone 与车机蓝牙配对，`配置设备` 里**只勾「音频」**，电话 1/2 取消
- 若 `配置设备` 里根本没有「音频」选项 → **6NH 配置无 A2DP** → 有画面没声音，这条路走不通（上游社区另有走 a2i 直写功放的改造分支，本项目未采用，也未验证）

---

## 六、已知问题速查

| 现象 | 原因 | 对策 |
|---|---|---|
| 31 端口不通，车机报"无法操作" | 补丁版本与固件不匹配 | 升固件到含 255 的版本，或改用 FeatureInstaller FSC 码 |
| 车机报"USB 软件版本过旧" | 包比车机版本低 | 换 `UPD05081.bin` |
| 菜单完全没有 | `applicationType` 对应的入口不存在 | 改 `VehicleInformation`(8) 或 `Multimedia`(1) |
| 菜单出现了但倒车回不去 | 该应用类型的返回逻辑不对 | 改 `TerminalUI`(7)（12-11 实车验证可回）；`CarSharing`(16) 实车回不来 |
| 倒车后停在摄像头画面、按键没反应 | **PDC 视图仍在顶层**（原厂保持窗口），不是故障 | 行驶几米或等超时，PDC 放手后自动回；急用按 MEDIA |
| 倒车后卡"设备已连接"、音乐还在 | iDrive 没有还页（旧版 `g_pdcActive` 未清零也会有同样表现） | 换 `TerminalUI`(7)；旧版可临时 `rm -f /fs/ram3/nbt-aa-hidden` |
| 有画面没声音 | 6NH 无蓝牙音频流 | 先确认 `配置设备` 里有没有「音频」项；没有就是硬件配置缺失，插件解决不了 |
| ISTA 报"主机被未授权访问" | `SYS_DEBUG=0x01` 的副作用 | 不影响使用；改回 `0x00` + store + 清码即可 |
|  installer 报错但功能正常 | 作者已知行为 | 先 ssh 验证，别看红字就重跑 |

---

## 七、常用命令速查

### 连车机（永久 22 端口）

```powershell
ssh -o HostKeyAlgorithms=+ssh-rsa -o KexAlgorithms=+diffie-hellman-group14-sha1 -o Ciphers=+aes128-cbc -o MACs=+hmac-sha1 -o PubkeyAuthentication=no root@169.254.199.99
```
密码 `ts&SK412`

### 端口验证

```powershell
Test-NetConnection 169.254.199.99 -Port 22
```

### 车上排障

```sh
# 版本与槽位（12-09 起用 version + slot，不再有 VERSION 文件）
cat /var/opt/hmi/data/rw/NbtAndroidAutoRT/slot
cat /var/opt/hmi/data/rw/NbtAndroidAutoRT/slot-a/version
# 当前生效的 applicationType
grep -n 'pluginApp applicationType' /var/opt/hmi/data/rw/NbtAndroidAutoRT/slot-a/NbtAndroidAuto.xml
# 日志
tail -40 /var/opt/hmi/data/rw/NbtAndroidAutoRT/logs/nbt-aa-plugin.log
pidin | grep -i -E "native_service|nbt_"
# PDC 状态：挂 D 卡画面时看这个数字是不是 2
cat /fs/ram3/nbt-aa-pdc
```

> 这台主机的 QNX 环境被裁过：**没有 `head`**，`ps` 要换成 `pidin`，`&&` 要换成 `;`。`nbt-aa-hidden` 这个应急文件只在 12-04 版存在，12-09 起没有了。

### 重启方式

| 目的 | 操作 |
|---|---|
| 重载 HMI（读插件描述） | 长按音量旋钮 30 秒，屏幕全黑松手 |
| 整机断电（跑 boot.sh） | 熄火 → 锁车 → 等 5–10 分钟 → 通电 |

---

## 八、当前状态与后续

**已完成（12-11）**

1. 12-09 版装进 `slot-a`，版本 `2026.12.09.17-4355f6bc+CLEAN`
2. `applicationType` 由 `CarSharing` 改为 `TerminalUI`，倒车返回实测通过
3. 记录 PDC 保持窗口的原厂行为，不再当故障处理

**还没做（都不影响日常使用）**

1. ~~补菜单入口~~ **不需要了。** 入口在 多媒体 → Apple CarPlay，由音源注册提供，与 `applicationType` 无关。原先计划的 `REMOTE_HMI` + `TERMINALUI` 编码可以放弃——它为的是让 ConnectedDrive 出现行，而多媒体这条路已经够用。
2. **长按 BACK 在 7 下无效**：这是应用路由决定的，不是配置漏了。也没必要修，多媒体入口两步就到。
3. 顺手：车辆信息 → 运动仪表，看功率/扭矩表是否已经在（328i 通常默认有）

---

## 九、风险与边界

| 项 | 说明 |
|---|---|
| 变砖风险 | 主机写坏 = 二手 NBT 800–1500 元，这是止损成本 |
| 测试覆盖 | 上游主要在一台 2014 F07 上跑通，其他 I-Step 靠社区反馈 |
| 保修 | 2014 年的车，早过保 |
| 禁用命令 | **不要** 在主机上执行 `/sbin/shutdown`，有整车断电才恢复的实例 |
| 12-09 新版 | A/B 双槽有回退保护，但默认的 `CarSharing`(16) 在实车上倒车回不来（12-11 实测），必须手改成 `TerminalUI`(7) |
| 盗版软件 | E-Sys 是宝马内部软件，无合法公开下载，论坛包多是破解 + 30GB psdzdata，**不建议碰** |

---

## 十、出处、参考与版权

### 本项目的技术来源

车上跑的东西**没有一行是我写的**。整个改造能成立，靠的是下面这个开源项目的作者把 NBT 的投屏协议逆出来并做成可安装的插件。本文只记录我在这台车上执行、验证、踩坑、定位问题的那部分，属于**使用记录**，不属于作品再发布。

| 项目 | 作者 | 地址 | 许可证 | 本文的用途 |
|---|---|---|---|---|
| `nbt-aacp`（原名 `nbt-android-auto`） | valinet | https://github.com/valinet/nbt-aacp | **GPL-3.0** | 唯一在实车上使用的插件与安装器来源；其 `docs/PARKING-RETURN.md` 是第四节第 10 条「倒车回不去」的判断依据，`docs/SSH-ACCESS-SERIAL.md` 是串口兜底方案的来源 |
| `nbt-android-auto`（同名分支） | JayJay3071 | https://github.com/JayJay3071/nbt-android-auto | 见仓库 | 交叉比对代码差异，**未在车上使用** |
| BMW ISTA / ISTA-P 派生的 NBT SWIP 更新机制 | 宝马官方 | — | 宝马版权 | 第三、五节对补丁包结构的分析，属于对已获取文件的静态阅读，未分发 |

### 引用与再发布边界

1. **代码**：本文档与仓库内**不含**上游任何源码、二进制或补丁。`05_源码快照 / nbt-valinet` 是本地 clone，已被 `.gitignore` 排除，不入库。要看代码请直接 clone 上游。
2. **插件与安装器**：`04_CarPlay插件安装器\` 下的 exe 由 valinet 构建并发布在 GitHub Releases，本项目只记录版本号与 SHA256 用于校验，不入库、不转存、不提供下载。
3. **固件**：`UPD05081.bin` 为宝马版权文件，来源为宝马官方 CDN。本文只给出 URL 与哈希，不入库。
4. **HUTOOL**：付费流通软件，**不入库、不转存、不给出获取渠道**。本文只描述其 `Patching → NBT SSH` 功能的输入与输出（生成了一个什么包、包里有什么），不提供程序本体。需要它请自行解决授权来源。
5. **本文档文字与图片**：由我整理，采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh)。转载需署名、非商业、同协议共享。

### 如果上游作者认为越界

本文档对 `nbt-aacp` 的描述属于技术评论与使用说明，未复制其代码。若作者（valinet）认为某段内容需要调整或删除，提 issue 或直接联系，**收到即改**。

### 其他参考

| 内容 | 地址 |
|---|---|
| 停车返回原理（上游文档） | `docs/PARKING-RETURN.md`（上游仓库内，本地快照亦有） |
| 串口开 SSH 兜底方案 | `docs/SSH-ACCESS-SERIAL.md`：pin3=RX、pin4=TX、115200 8N1、3.3V TTL |
| 固件 CDN 路径 | `https://static.bmw.com/content/dam/bmw/staticContent/static_bmw_com/bluetooth/updates/bmw/bin/` |

---

## 附录：关键决策记录

| 决策 | 理由 |
|---|---|
| 不用 FeatureInstaller 买码（200 元） | 先走 0 成本的固件升级路线，成功了就省下 |
| 用 UPD05081 而不是 05074 | 05074 被车机判定"过旧"，05081 是 CDN 上 NBT 的终点版本 |
| 补丁包改名 UPD12345.BIN | 车机只认 `UPD` 前缀 |
| applicationType 选 VehicleInformation 而非 Multimedia | Multimedia 停车画面后必卡；VehicleInformation 有入口且不抢音源 |
| 升级 12-09 而不是继续改 XML | 上游换了整条思路（无菜单 + 空应用 ID），比自己 hack 更可持续 |
| 不装 E-Sys，改推荐 BimmerCode | 只为两个参数，不值得搭 30GB 环境和破解 token |
