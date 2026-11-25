+++
date = '2026-08-24T23:37:51+08:00'
title = '硬盘信息查询'
+++

本文介绍 Linux 下查询硬盘各类信息的常用命令，覆盖槽位号、序列号（ESN）、健康状态、寿命、坏道等场景。

## 1. 工具总览

| 工具 | 包名 | 用途 |
|---|---|---|
| `smartctl` | smartmontools | SMART 信息、健康状态、温度、寿命、坏道（SATA/SAS/NVMe） |
| `nvme` | nvme-cli | NVMe 专用命令 |
| `hdparm` | hdparm | ATA 硬盘详细参数 |
| `lsblk` | util-linux | 块设备树状视图 |
| `lsscsi` | lsscsi | SCSI/SATA 设备列表 |
| `sg_inq` / `sg_logs` | sg3_utils | SCSI 通用命令 |
| `storcli64` / `perccli64` | LSI/Broadcom RAID | 硬件 RAID 卡管理 |
| `sas2ircu` / `sas3ircu` | LSI SAS | SAS 扩展器管理 |
| `badblocks` | e2fsprogs | 坏道扫描 |

安装：

```bash
# Debian / Ubuntu
sudo apt install smartmontools nvme-cli hdparm lsscsi sg3-utils

# RHEL / CentOS
sudo yum install smartmontools nvme-cli hdparm lsscsi sg3_utils
```

## 2. 列出所有磁盘

### 2.1. 块设备树状视图

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,WWN,TRAN
```

### 2.2. 按 SCSI / SATA 设备列出（含物理路径）

```bash
lsscsi
```

典型输出：

```
[0:0:0:0]    disk    ATA      Samsung SSD 870 SDB1234A  /dev/sda
[1:0:0:0]    disk    ATA      WDC WD10JPVX-22J  WD-WX11AB  /dev/sdb
[3:0:0:0]    disk    NVMe    Samsung SSD 980 PRO  S5GXNG0M812  /dev/nvme0n1
```

`[H:C:T:L]` 是 `Host:Channel:Target:Lun`，对定位物理槽位很有用。

### 2.3. 按物理路径查看

```bash
ls -l /dev/disk/by-path/
ls -l /dev/disk/by-id/    # 包含型号、序列号、WWN
```

## 3. 槽位号 / 物理位置

### 3.1. 通过 `lsscsi`

```bash
lsscsi -t
```

带 `-t` 显示 SCSI 层的 transport 信息，可用于定位磁盘插在哪个 HBA / 哪个槽位。

### 3.2. 通过 `/sys`

```bash
# 查看磁盘对应的物理路径
cat /sys/block/sda/device/path

# NVMe 盘的命名空间 / 控制器
ls /sys/class/nvme/
```

### 3.3. 硬件 RAID 卡下定位槽位

不同厂商命令不同，详见第 7 节。

## 4. 序列号 / ESN

### 4.1. `smartctl`（最通用）

```bash
sudo smartctl -i /dev/sda
```

输出关键字段：

- `Model Family` / `Device Model`
- `Serial Number`
- `Firmware Version`
- `User Capacity`

### 4.2. `hdparm`（ATA）

```bash
sudo hdparm -I /dev/sda | grep -E "Model|Serial|Firmware"
```

### 4.3. NVMe

```bash
sudo nvme id-ctrl /dev/nvme0n1 | grep -E "^sn|^mn"
```

或：

```bash
sudo nvme list
```

### 4.4. `lsblk`

```bash
lsblk -o NAME,SERIAL,MODEL
```

## 5. 健康状态

### 5.1. SMART 总体评估

```bash
sudo smartctl -H /dev/sda
```

输出：

- `SMART overall-health self-assessment test result: PASSED`：健康
- `FAILED!`：硬件故障预警，需立即备份

### 5.2. 完整 SMART 信息

```bash
sudo smartctl -a /dev/sda
```

输出包含：

- 设备信息（型号 / 序列号 / 固件）
- 健康自评估结果
- SMART 属性表（关键属性见第 8 节）
- 自测日志

### 5.3. NVMe 健康状态

```bash
sudo nvme smart-log /dev/nvme0n1
```

关键字段：

- `critical_warning`：位掩码，非 0 即告警
- `temperature`：当前温度
- `percentage_used`：已用百分比（100 表示达到标称寿命）
- `media_and_data_integrity_errors`：介质错误计数
- `power_on_hours`：累计通电小时

## 6. 寿命 / 磨损

### 6.1. SATA SSD

```bash
sudo smartctl -A /dev/sda | grep -E "Wear_Leveling_Count|Percentage_Used|Media_Wearout_Indicator"
```

关键属性：

- `Wear_Leveling_Count`（ID 177）：剩余寿命百分比，100 为全新，0 为耗尽
- `Media_Wearout_Indicator`（ID 231）：Intel / Samsung 专用
- `Percentage_Used`（ID 231 NVMe 风格）：NVMe 接口也用此 ID

### 6.2. NVMe

```bash
sudo nvme smart-log /dev/nvme0n1 | grep -E "percentage_used|endurance"
```

或通过 raw SMART：

```bash
sudo smartctl -a /dev/nvme0n1 | grep -i "percentage"
```

### 6.3. SAS 机械盘

机械盘寿命通常不通过"磨损"评估，而是看：

- `Load_Cycle_Count`（ID 193）：磁头加载次数，过高可能预示机械疲劳
- `Power_On_Hours`（ID 9）：累计通电小时

## 7. 坏道 / 重映射扇区

### 7.1. SMART 中的坏道指标

```bash
sudo smartctl -A /dev/sda | grep -E "Reallocated|Current_Pending|Offline_Uncorrectable"
```

| 属性 | ID | 含义 |
|---|---|---|
| `Reallocated_Sector_Ct` | 5 | 已重映射的坏扇区数（非 0 即需关注） |
| `Current_Pending_Sector` | 197 | 等待重映射的扇区（>0 应警惕） |
| `Offline_Uncorrectable` | 198 | 不可恢复的错误扇区 |
| `Reported_Uncorrect` | 187 | 上报给主机的不可恢复错误数 |

### 7.2. 主动扫描坏道

`badblocks` 只能扫整盘（不能在已挂载的文件系统上运行）：

```bash
# 卸载或卸载后执行
sudo umount /dev/sda1

# 只读扫描（非破坏性）
sudo badblocks -sv /dev/sda

# 写测试（会破坏数据，仅对新盘或备份盘使用）
sudo badblocks -wsv /dev/sda
```

### 7.3. 文件系统层坏道扫描

```bash
sudo e2fsck -c /dev/sda1   # ext 系列
sudo xfs_repair -n /dev/sda1 # xfs（-n 只读检查）
```

## 8. 硬件 RAID 卡

不同厂商命令差异较大，常见如下：

### 8.1. LSI / Broadcom（`storcli` 或 `perccli`）

```bash
# 查看所有控制器
sudo storcli64 show

# 查看控制器 0 的所有磁盘（含槽位）
sudo storcli64 /c0 show all

# 查看单盘 SMART
sudo storcli64 /c0/e252/s0 show all
```

### 8.2. Dell PERC

`perccli` 是 Dell 版 storcli，用法相同：

```bash
sudo perccli64 /c0 show all
```

### 8.3. HPE Smart Array

```bash
sudo hpssacli ctrl all show config
sudo hpssacli ctrl slot=0 ld all show
sudo hpssacli ctrl slot=0 pd all show
```

### 8.4. Adaptec

```bash
sudo arcconf getconfig 1
sudo arcconf getconfig 1 pd
```

## 9. 监控与告警（`smartd`）

`smartmontools` 自带 `smartd` 守护进程，可以周期性扫描并告警。

### 9.1. 启用

```bash
sudo systemctl enable --now smartd
```

### 9.2. 配置文件 `/etc/smartd.conf`

默认：

```
DEVICESCAN -a -o on -S on -n standby -W 5,40,45 -H -l selftest -m root
```

常见修改：把 `DEVICESCAN` 改成具体设备，并指定告警邮箱：

```
/dev/sda -a -o on -S on -W 5,40,45 -H -l selftest -m your@email.com
/dev/sdb -a -o on -S on -W 5,40,45 -H -l selftest -m your@email.com
/dev/nvme0n1 -a -H -W 5,40,45 -m your@email.com
```

参数含义：

- `-a`：监控所有 SMART 属性
- `-o on`：启用离线数据采集
- `-S on`：启用自动自检
- `-W 5,40,45`：温差 5℃、最高 40℃、最低 45℃ 时告警
- `-H`：健康状态变化时告警
- `-m email`：告警发到此邮箱（需本机或转发邮件可用）

### 9.3. 测试告警是否生效

```bash
sudo smartd -M test -m your@email.com
```

## 10. 常用 SMART 属性速查

| ID | 属性 | 含义 |
|---|---|---|
| 1 | Raw_Read_Error_Rate | 底层读错误率（厂商定义） |
| 5 | Reallocated_Sector_Ct | 已重映射扇区数 |
| 9 | Power_On_Hours | 通电小时数 |
| 187 | Reported_Uncorrect | 上报不可恢复错误 |
| 188 | Command_Timeout | 命令超时次数 |
| 193 | Load_Cycle_Count | 磁头加载计数 |
| 194 | Temperature_Celsius | 当前温度 |
| 197 | Current_Pending_Sector | 待重映射扇区 |
| 198 | Offline_Uncorrectable | 离线不可纠正错误 |
| 199 | UDMA_CRC_Error_Count | 数据线 CRC 错误（>0 多为线缆问题） |

## 11. 参考

1. [smartctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/smartctl.8.html)
2. [smartmontools — smartmontools.org](https://www.smartmontools.org/)
3. [nvme-cli — GitHub](https://github.com/linux-nvme/nvme-cli)
4. [storcli — Broadcom](https://www.broadcom.com/support/knowledgebase/1211161496094)