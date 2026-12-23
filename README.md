# oplus_secure_guard_new 说明

`oplus_secure_guard_new` 是 OPlus/ColorOS 内核中的安全检测模块，属于 `secureguard_new` / `rootguard_new` 体系。它运行在内核层，通过 hook 监视 root 进程的可执行文件执行、SELinux 策略重载、敏感文件系统操作等行为，并通过内核日志和用户态安全服务上报事件。

在 ColorOS 17 / Realme UI 17 上，这个模块通常会在开机早期加载，常见日志标签为：

```text
[secureguard_new][root_check]
```

## 生效条件

该模块的检测强度与设备启动状态有关。常见情况是：

- `ro.boot.verifiedbootstate=orange`：设备处于解锁状态时，部分检测逻辑可能不启用
- `ro.boot.verifiedbootstate=green`
- `ro.boot.vbmeta.device_state=locked`

在 green/locked 状态下，`root_check` 会明显收紧，开始拦截 root 进程执行。

确认命令：

```sh
getprop ro.boot.verifiedbootstate
getprop ro.boot.vbmeta.device_state
getprop ro.build.display.id
```

## 核心拦截逻辑

从 OPlus 公开的内核实现看，`oplus_secure_guard_new` 会 hook `do_execveat_common`，在进程执行新程序时检查可执行文件路径。简化后的逻辑是：

```c
if (路径不在 /data 下) 放行;

if (路径在 /data/local/tmp
    或 /data/nativetest
    或 /data/nativetest64) {
    豁免，不阻止执行;
}

if (current_uid != 0) {
    记录 execve_report;
} else {
    记录 execve_block;
    上报异常 root 执行;
}
```

它不是根据程序名拦截，而是看：

1. 可执行文件是否位于 `/data` 下
2. 执行时是否是 root（UID 0）
3. 路径是否属于明确豁免的目录

因此：

```text
/data/adb/modules/quickcharge/bin/qcmon
```

属于 `/data` 下的普通路径，以 root 执行时会命中 `execve_block`。

而：

```text
/data/local/tmp/qcmon
```

位于内核明确豁免的目录，可以正常执行。

## 日志中的误导信息

常见日志类似：

```text
[secureguard_new][root_check]oplus_report_execveat_new, common /data/adb/modules/quickcharge/bin/qcmon result execve_block
[secureguard_new][root_check]LIKE:guard: detect abnormal current_uid not 0 so need kill!
```

这里的 `current_uid not 0` 文案容易让人误解。实际内核代码中，进入 `execve_block` 的是 root 分支，也就是 `current_uid() == 0`。日志文案和实际条件并不一致，不能按字面理解为“非 root 被杀”。

## 对 root 模块的影响

在 ColorOS 17 的 green/locked 设备上，以下程序可能被拦截：

- `/data/adb/modules/.../bin/...`
- `/data/adb/ksud`
- `/data/app/.../lib/...` 下以 root 执行的二进制
- 其他不在豁免目录、但位于 `/data` 下的 root 可执行文件

典型表现：

- 进程启动后很快退出
- `daemon.pid` 还指向旧 PID
- 心跳文件 `hb` 长时间不更新
- 后续 PID 被 Google Play 服务或其他进程复用
- WebUI 误显示“运行”

## 常见处理方式

### 1. 改到豁免路径执行

把二进制复制到：

```text
/data/local/tmp/
```

再执行。这是目前 Quick Charge 采用的方式，改动最小，也不卸载系统安全模块。

### 2. 开机早期卸载 SecureGuard

通过 KernelSU `initrc` 在 `on post-fs` 阶段循环检查并卸载：

```text
oplus_secure_guard_new
```

代表项目：

[kayro-secureguard-lite](https://github.com/jeoor/kayro-secureguard-lite)

这种方式更彻底，但需要：

- KernelSU 支持 initrc 注入
- 标准启动模式，不能是 late-load
- 会降低系统安全检测能力

### 3. 内核层直接禁用

通过内核补丁拒绝加载 `oplus_secure_guard_new`。这种方式最彻底，但需要修改或替换内核。

## 参考源码

[oplus_secure_harden.c](https://github.com/Oneplus-Ce5/android_kernel_modules_oneplus_mt6897/blob/lineage-22.2/oplus/kernel/secureguard/gki2.0/rootguard_new/oplus_secure_harden.c)

## 许可

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

**MITNC-1.0（MIT + No Claude License）**，全文见 [`LICENSE`](LICENSE)。
