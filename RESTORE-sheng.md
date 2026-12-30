# ErhaiStatus sheng 定制版恢复说明

原仓库：https://github.com/yzddmr6/ErhaiStatus（v1.2.0 基线）
定制：Xiaomi Pad 6S Pro (sheng) macOS，2026-12-30 alixea 实测正常。

## 定制改动（src/SystemMetrics.m）
1. 电池类名 `AppleSmartBattery` → `ShengBattery`（sheng 无 AppleSmartBattery 节点，不改面板显示电量不可用）。
2. 菜单栏瓦数修复：Voltage/InstantAmperage 读取移出 `if (full)`，菜单栏 idle 路径也能 V×A 算瓦数（原版只读 PowerTelemetryData，ShengBattery 不发布，菜单栏恒 0W，点开面板才更新）。
3. 插电时 inputW 兜底改用 batteryW（AdapterDetails 无功率时不再显示 0W）。
补丁文件：menubar-watts-fix.patch；排查记录：NOTES.md。

## 恢复步骤（格式化后）
1. 源码：本目录 repo/（已含改动）或 erhai-src.tgz 解压。
2. 构建（平板上，Xcode 已装）：
   build.py 需设 SDK/CC/LD/SIGNER 环境变量，SIGNER=true 跳过内置签名，随后手动 ad-hoc 签名：
   ```bash
   codesign --force --deep --sign - ErhaiStatus.app
   codesign --verify --deep --strict ErhaiStatus.app
   ```
3. 安装：替换 /Applications/ErhaiStatus.app，去隔离属性后启动。
4. profile：本目录 profile.json5 装到 `/Library/Application Support/ErhaiStatus/profile.json5`，装后重启 app。
   profile 内容：Adreno 740、ShengBattery 温度、ShengEthernet/ShengWifiInterface 网卡类、MiPPS 快充等 sheng 映射。
5. 实测：不点面板看菜单栏瓦数约 2 秒更新且非 0；插电同样确认；面板电量百分比正常。

## 注意
- 不要装官方原版覆盖：会丢 ShengBattery 类名和瓦数修复。
- 网络速度读数低于活动监视器是采样口径差异，以活动监视器为准。
- CPU/GPU 频率温度等指标 sheng 未暴露，面板缺失属正常。
