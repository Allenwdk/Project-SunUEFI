# 把上游 Nanosic WN8030（piano 版）驱动移植到 uke —— 完整改动清单

**读者对象**：拿到上游当前版 `hid-nanosic-wn8030.c`（piano 版驱动，2234 行，见下面「基线版本」）、要把它在 uke（小米平板 7 / POCO Pad X1，SM7675，代号 `uke`）上跑起来的 agent/开发者。

**怎么用这份文档**：按第 3、4 章逐条改，每条都写了「现象 → 原因 → 改哪里 → 怎么验证」。第 5 章是构建与交付，第 6 章是验收标准，第 7 章是症状索引（出问题先查这里），第 8 章是实测算出来的常量，可以直接抄。

**基线版本（先看这条）**：本文以 **2026-11-25 的上游驱动**为基线 —— `refs/nanosic/hid-nanosic-wn8030-upstream-2026-11-25.c`，**2234 行 / 70,891 字节**，等于 `patches/linux/7.3/` 里 8 个 nanosic 补丁按序应用后的结果（清单见第 9 章末）。上游在这个版本里已经做好 **Fn 层、键盘背光默认值与 LED 管理、唤醒排空 + 唤醒后恢复保活、拒绝不支持的 report 请求、触摸板整帧释放、tablet-mode、hinge ABI** —— 这些**全部保持上游原样，移植时一行都不要改**（背光/LED 怎么接是上游的事，不在本文范围）。

**结论先行**：piano 版**不能**直接用在 uke 上。

- 驱动本体要改 **9 处**（第 3 章 3.1–3.9）
- i2c 控制器模块还要改 **2 处**（第 4 章；不改，键盘驱动根本到不了 MCU）
- **通用、不必改**的部分：键盘 HID 描述符（142 字节，两边逐字节相同）、MCU 帧格式/寄存器/命令、固件下载协议
- **参考实现**：`keyboard/driver/hid-nanosic-wn8030.c`（2459 行 / 81,163 字节），是在更早的 2066 行基线上做的，相对它自己的基线实测 **+380 / −22 行**；uke 的变体参数见 8.4

---

## 0. 先分清两个"驱动"，别拿错东西

| | UEFI 版 | Linux 版（本文对象） |
|---|---|---|
| 来源 | `Project-SunUEFI` 的 `uefi/components/pogo-product/PianoPogo*.c`、`uefi/core/board/PianoPogo*.c` | `Project-SunUEFI` 的 `patches/linux/7.3/*nanosic*.patch` 补丁系列（源自 `blu-sharky/linux-piano` 的 fork；上游已把那个子模块删掉）→ `hid-nanosic-wn8030.c` |
| 运行环境 | UEFI DXE，输出 EFI SimpleTextIn/SimplePointer | Linux HID 子系统 |
| 能否互搬 | **代码一行都搬不过来** ✗ | — |
| 能借的东西 | 协议/寄存器/帧格式/上电时序的**事实**，可交叉验证 ✓ | — |

本文只讲 **Linux 版**。UEFI 版的板级参数（引脚 188/95/3/97、轨 L14/L11、总线 QUP1 SE6）**全部不适用于 uke**，不要照抄。

**权威事实来源**（本次核对用）：
- 协议常量与流程：`Project-SunUEFI` `origin/main`（`a623cfb`, 2026-11-25）的 `uefi/components/pogo-product/PianoPogoMcu.h` 与 `docs/devel/boot/uefi-console.md`
- uke 侧硬件事实：实机 `live.dts` + 实机日志 + Android 侧同机测量（第 8 章列了全部数值）

---

## 1. 通用 vs 必须改（总表）

| 项目 | 状态 | 说明 |
|---|---|---|
| 键盘 HID 描述符 | **通用** ✓ | uke 三段（kbd/mouse/consumer）拼起来 = piano 的 142 字节，逐字节相同 |
| 触摸板 HID 描述符 | **必须换** ✗ | uke 自己的是 **277 字节**；piano 的是 316 字节 |
| MCU 帧格式（reg 0x4C 读 68 字节、首字节 `&0x7F == 0x57`、四种 report 路由） | **通用** ✓ | 见第 3.3 节末尾的澄清 |
| 寄存器/命令（0x4C 运行、0x5C bootloader、命令 0x21/0x23/0x25/0x2E…） | **通用** ✓ | 同上 |
| 固件下载协议（头部 64 B / 每包 503 B / verify / start） | **通用** ✓ | 但 uke 上**实际不需要走这条路**（第 3.3 节） |
| 固件二进制 | **必须用 uke 自己那份** ✗ | 见第 8 章，两版不同，混用会刷坏 MCU |
| 引脚号 / 复位极性 / 电源轨 | **必须按 uke 改** ✗ | 第 3.4–3.6 节 |
| 中断获取方式 | **必须改** ✗ | uke 的 DT 没有可用的 `interrupts`，第 3.7 节 |
| Fn 层 / 背光 / LED / 唤醒与保活 / tablet-mode / hinge | **保持上游，不改** ○ | 2026-11-25 上游版已含，见本文开头「基线版本」 |
| i2c 控制器的 compatible / 时钟名 | **必须改**（另一个模块）✗ | 第 4 章 |

---

## 2. 移植前先确认三件事

1. **目标内核**：uke 上跑的是官方镜像里的 `7.2.9-senemos-uke`（`uname -a` 可查）。驱动模块的 vermagic 必须与它一致。
2. **DT 来自引导程序**：在 uke 上，`nanosic@4c` 的属性名是**高通下游风格**，不是主线绑定。想改 DT 是不可行的（configfs overlay 在这个内核上返回 EPERM），所以**所有适配都必须在驱动里做**。
3. **不要动分区**：开发方式是 `fastboot boot <镜像>`（纯 RAM），驱动/固件/脚本都放在内核内嵌的 initramfs 里。镜像构造规则见第 5.3 节。

---

## 3. 驱动本体改动（`hid-nanosic-wn8030.c`）

### 3.1 加 `nanosic,803` 匹配

**现象**：驱动加载成功（`insmod` 返回 0、`/proc/modules` 里有），但键盘的 i2c 从设备上**没有任何 driver**，`/proc/bus/input/devices` 里也没有新设备。

**原因**：uke 的 DT 节点写的是 `compatible = "nanosic,803"`（实机确认），而基线只认 `nanosic,wn8030-piano` / `nanosic,wn8030-sheng`。名字不匹配 → `of_driver_match_device()` 失败 → probe 根本不会被调用。

**改**（在 `nanosic_wn8030_of_match[]` 里加一条，指向 uke 变体）：

```c
static const struct of_device_id nanosic_wn8030_of_match[] = {
    { .compatible = "nanosic,wn8030-piano", .data = &nanosic_wn8030_piano },
    { .compatible = "nanosic,wn8030-sheng", .data = &nanosic_wn8030_sheng },
    { .compatible = "nanosic,wn8030-uke",   .data = &nanosic_wn8030_uke   },  /* 可选，方便自测 */
    { .compatible = "nanosic,803",          .data = &nanosic_wn8030_uke   },  /* ★ uke 引导程序 DT 就是这么写的 */
    { }
};
```

**验证**：`/sys/bus/i2c/devices/<bus>-004c/driver` 存在（`<bus>` 在 uke 上是 5）。

---

### 3.2 触摸板描述符换成 uke 自己的

**现象**：键盘按键可用，但触摸板坐标完全错乱/无反应/注册失败。

**原因**：HID 描述符描述 report 的布局，uke 的触摸板报文和 piano 不是同一套。实测：uke 三段描述符共 277 字节，piano 触摸板单独就是 316 字节。**键盘那 142 字节两边逐字节相同**，所以只有触摸板需要换。

**改**：

```c
/* 1) 放进一份 uke 自己的触摸板描述符（从实机 /sys/.../report_descriptor 抓，或从
      原厂 nanosic_driver.ko 的 HID 描述符表取），命名 uke_touchpad_descriptor */
static const u8 uke_touchpad_descriptor[] = { /* … 277 字节 … */ };

/* 2) uke 变体引用它（键盘描述符继续用 piano 的，不要动） */
static const struct nanosic_wn8030_variant nanosic_wn8030_uke = {
    .kbd_rdesc = piano_keyboard_descriptor,   /* 142 B，与 uke 实机一致，保持不动 */
    .kbd_rsize = sizeof(piano_keyboard_descriptor),
    .tp_rdesc  = uke_touchpad_descriptor,     /* ★ 277 B */
    .tp_rsize  = sizeof(uke_touchpad_descriptor),
    ...
};
```

> 新基线的变体结构体还要求填 `caps_led_mask` / `packed_reports` / `reset_ms` / `boot_ms` / `wake_ms` / `bl_write_ms` / `kbd_backlight_default` 这几个字段，uke 的取值见 8.4。其中 `kbd_backlight_default` 填 **0**（= 保持背光关闭，与已验收镜像的行为一致）；背光/LED 的接入逻辑本身保持上游，不在本文范围。

**验证**：`/proc/bus/input/devices` 里触摸板的 `N: Name=` 与 `H: Handlers=` 正常，触摸板移动能产生事件（`/dev/input/eventN` 有数据）。

---

### 3.3 boot ID 校验：0xC8 在 uke 上要放宽（不是"uke 的 ID 不同"）

**背景（piano 的完整流程，来自 SunUEFI `docs/devel/boot/uefi-console.md`）**：

> 释放复位 → 等待 500 ms 让 bootrom 启动 → 释放睡眠 → **确认 bootrom ID 为 `0xC8`**、状态为 0 → 下载 RAM 固件（头部 + 每包 503 字节）→ 固件启动后先查询 MCU 版本 → 发送键盘上电命令 → 之后每 12 秒重发供电请求

对应寄存器：`BOOT_REGISTER = 0x5C`、`BOOT_ID = 0xC8`、`RUNTIME_REGISTER = 0x4C`。

**现象**：probe 到这一步返回 `-EINVAL`：
```
nanosic_wn8030 5-004c: unexpected bootloader id 0x57
nanosic_wn8030 5-004c: probe with driver nanosic_wn8030 failed with error -22
```

**原因（重要，别写错）**：`0x57` **正好是运行期报文的同步字节**（`RUNTIME_REGISTER 0x4C` 读 68 字节帧的首字节）。所以这不是"uke 的 boot ID 是 0x57"，而是**那一刻 MCU 已经不在 bootrom、应用已经跑起来了**（复位释放后 500 ms，uke 的 MCU 比 piano 更快进入应用）。旁证：越过这条之后 probe 一路成功、HID 设备注册完成，**全程没有下载固件** —— 说明 uke 的 MCU 自带可用固件，不需要走 bootrom 下载流程。

**改**：把硬校验降级为提示（语义：不在 bootrom ⇒ 已经跑应用 ⇒ 跳过固件下载，继续后面流程）：

```c
/* 原： */
if (boot_id != 0xc8) { dev_err(..., "unexpected bootloader id 0x%x\n", boot_id); return -EINVAL; }
/* 改成： */
if (boot_id != 0xc8) {
    dev_warn(nanosic->dev, "bootloader id 0x%x (expected 0xc8 for piano, continuing)\n", boot_id);
    return 0;
}
```

**验证**：日志出现上面那条 warn，且 probe 继续往下走（后续看到 HID 注册）。

> ⚠️ **不要和 SunUEFI 的 `ff7098b` 混淆**：那条提交放宽的是**运行期帧首字节**（`(Frame[0] & 0x7F) == 0x57`，最高位可能合法置位 `0x57↔0xD7`），是 0x4C 的报文路径；本节是 0x5C 的 bootloader 路径。两件不同的事。

---

### 3.4 vendor 引脚属性 + 手工认领 GPIO

**现象**：probe 在取 GPIO 处失败：
```
nanosic_wn8030 5-004c: failed to get reset gpio
```
（或把 GPIO 改成可选项后，能过，但后面 MCU 不理人。）

**原因**：uke 的 DT 用的是 vendor 属性名 `reset_pin` / `status_pin` / `sleep_pin` / `irq_pin`，每个都是 `<&tlmm 引脚号 flags>`；主线驱动用的是 `reset-gpios` 这类标准名。**而"按任意属性名取 GPIO"的接口（`devm_gpiod_get_from_of_node`）在这个内核里没有导出**，不能直接用。

**改（两件事）**：

1）主 probe 里把三根线改为**可选**（DT 里没有标准属性，取不到是正常的）：

```c
nanosic->reset_gpio  = devm_gpiod_get_optional(nanosic->dev, "reset",  …);
nanosic->status_gpio = devm_gpiod_get_optional(nanosic->dev, "status", GPIOD_IN);
nanosic->sleep_gpio  = devm_gpiod_get_optional(nanosic->dev, "sleep",  …);
```

2）新增一个按 vendor 属性名认领 GPIO 的辅助函数（**只用导出 API**）：

```c
#include <linux/gpio/driver.h>    /* gpio_device_find_by_fwnode / gpiochip_request_own_desc */
#include <linux/gpio/machine.h>   /* enum gpio_lookup_flags */
#include <linux/of_platform.h>    /* of_find_device_by_node */

static struct gpio_desc *uke_vendor_gpio(const char *propname,
                                         enum gpiod_flags flags, const char *label)
{
    struct device_node *np, *ctl;
    struct gpio_device *gdev;
    struct gpio_desc *desc;
    const __be32 *p;
    int len;
    unsigned int hwnum;

    np = of_find_compatible_node(NULL, NULL, "nanosic,803");
    if (!np) return NULL;
    p = of_get_property(np, propname, &len);
    of_node_put(np);
    if (!p || len < 8) return NULL;

    hwnum = be32_to_cpu(p[1]);                            /* 第二格 = 引脚号 */
    ctl   = of_find_node_by_phandle(be32_to_cpu(p[0]));   /* 第一格 = 控制器 phandle */
    if (!ctl) return NULL;
    gdev = gpio_device_find_by_fwnode(of_fwnode_handle(ctl));
    of_node_put(ctl);
    if (!gdev) return ERR_PTR(-EPROBE_DEFER);

    desc = gpiochip_request_own_desc(gpio_device_get_chip(gdev), hwnum, label, 0, flags);
    gpio_device_put(gdev);
    return desc;
}
```

**必须避免的写法**：**不要按路径找控制器**。`tlmm` 只是 dts 里的**标签**，活树上的节点名是 `pinctrl@f000000`；写 `/soc/tlmm@f000000` 会得到 NULL，四根线全部认领失败（本项目的实测教训）。用属性里的 phandle 才可靠。

**uke 的实测引脚号**（第 8 章有原始属性值）：`irq_pin=116`、`reset_pin=127`、`status_pin=128`、`sleep_pin=98`。

**验证**：模块初始化日志出现 `vendor pins reset=ok status=ok sleep=ok`。

---

### 3.5 复位是**低有效**，并且要"先上电、再放复位"

**现象**：pin 全认领成功、电源也投过了，但 `status` 引脚一直读 0，第一条 i2c 写永远超时（`-110` / `-ETIMEDOUT`）。**和"MCU 没供电"完全无法区分。**

**原因**：uke 的 `reset_pin` 是**低有效**。Android 侧的实测（MCU 正常运行时读 `/sys/kernel/debug/gpio`）：`gpio127` = `out high`（释放）、`gpio98`(sleep) = `out low`（唤醒）、`gpio128`(status) = `in high`（就绪）。如果按"高有效"发脉冲，最后停在低电平 = **一直把 MCU 按在复位上**。

**改（模块初始化里的上电时序）**：

```c
/* 1) 先给电源轨投票（见 3.6），等 20 ms 让电源稳定 */
uke_power_keyboard_rails();
msleep(20);

/* 2) 复位低有效：拉低(复位) → 2 ms → 拉高(释放) */
gpiod_set_value_cansleep(uke_reset_gpio, 0);
msleep(2);
gpiod_set_value_cansleep(uke_reset_gpio, 1);

/* 3) 等 MCU 启动（variant.boot_ms，uke 用 500） */
msleep(500);

/* 4) 拉低 sleep = 唤醒 */
gpiod_set_value_cansleep(uke_sleep_gpio, 0);
msleep(50);

/* 5) 读一次 status（诊断用；uke 上实测读到 0 也不代表失败，见下） */
pr_info("... MCU reset/wake done, status pin = %d\n",
        uke_status_gpio ? gpiod_get_value_cansleep(uke_status_gpio) : -1);
```

**⚠️ 不要把 reset/sleep 交给驱动本体的 `power_on`**：驱动的 `power_on` 按"高有效"假设发脉冲（`set(1) → 2ms → set(0)`），会把刚释放的复位又拉回去。本项目只把 `status` 注入给驱动，reset/sleep 完全由模块初始化负责。

**验证**：日志 `MCU reset/wake done` 之后，i2c 不再超时、能读到 MCU 数据。（注意：uke 实测 `status pin` 即使键盘工作正常时也可能读到 0，不要拿它当唯一判据。）

---

### 3.6 键盘专用电源轨：主线注册不出来，要直接走 RPMh 投票

**现象**：驱动 probe 到第一次传输就 `-ETIMEDOUT`，MCU 完全不应答。`dmesg` 里没有任何 i2c 错误之外的线索。

**原因**：键盘的两颗专用轨是 `pmxr2230_l22`（3.3 V）和 `pmxr2230_l23`（1.8 V）。Android 侧的 `regulator_summary` 显示它们的**唯一消费者就是键盘**（`5-004c-vdd` / `5-004c-dvdd`），且 Android 下是 `enabled`。而在主线 Linux：
- 主线 `qcom,rpmh-regulator` 按节点名查 PMIC 表，`ldob22/ldob23` 不在表里 → 强绑也返回 `-ENODEV`；
- 厂商自带的 `qcom-rpmh-regulator-uke` 驱动拿不到这两个设备（卡在一条匿名 fwnode 依赖上）；
- 结果：**没有任何东西给这两颗轨上电**，MCU 永远没电。

**改**：在模块里直接用 RPMh 投票（`cmd_db_read_addr` 与 `rpmh_write` 都是导出符号）。

```c
#include <soc/qcom/cmd-db.h>     /* cmd_db_read_addr */
#include <soc/qcom/rpmh.h>       /* rpmh_write */
#include <soc/qcom/tcs.h>        /* RPMH_ACTIVE_ONLY_STATE, struct tcs_cmd */

#define UKE_REG_VRM_VOLTAGE 0x0     /* 电压寄存器偏移 */
#define UKE_REG_ENABLE      0x4     /* 使能寄存器偏移 */
#define UKE_REG_VRM_MODE    0x8     /* 模式寄存器偏移 */
#define UKE_PMIC5_LDO_HPM   7       /* PMIC5 LDO 的 HPM 模式值 */

static void uke_power_keyboard_rails(void)
{
    static const struct { const char *name; u32 mv; } rails[] = {
        { "ldob22", 3300 },   /* 3.3 V */
        { "ldob23", 1800 },   /* 1.8 V I/O */
    };
    for (int i = 0; i < ARRAY_SIZE(rails); i++) {
        u32 addr = cmd_db_read_addr(rails[i].name);   /* uke 实测 0x42800 / 0x42900 */
        if (!addr) { pr_warn("no RPMh address for %s\n", rails[i].name); continue; }

        /* 关键：要传"这颗轨自己的平台设备"——rpmh_write 通过 dev->parent 的
         * drvdata 找 RSC 控制器，传别的设备会拿到错误/NULL 的控制器。 */
        np   = of_find_node_by_path("/soc/rsc@17a00000/drv@2/rpmh-regulator-<name>");
        pdev = of_find_device_by_node(np);
        of_node_put(np);
        if (!pdev) continue;

        struct tcs_cmd cmd[3] = {
            { addr + UKE_REG_VRM_VOLTAGE, rails[i].mv,        1 },  /* 电压：单位 mV！ */
            { addr + UKE_REG_VRM_MODE,    UKE_PMIC5_LDO_HPM,  0 },  /* 模式 */
            { addr + UKE_REG_ENABLE,      1,                  1 },  /* 使能 */
        };
        rpmh_write(&pdev->dev, RPMH_ACTIVE_ONLY_STATE, cmd, 3);
        rpmh_write(&pdev->dev, RPMH_WAKE_ONLY_STATE,   cmd, 3);  /* 防 AP 空闲时轨掉电 */
        put_device(&pdev->dev);
    }
}
```

**三个容易踩的点**：
1. **电压单位是 mV**（主线驱动的实现是 `DIV_ROUND_UP(uV, 1000)`），写 µV 会差 1000 倍；
2. 必须投 **WAKE** 那一档，否则 AP 进低功耗时轨会掉、MCU 跟着重启；
3. 设备的 parent 必须是 RSC 的 `drv@2`，所以只能用这几颗轨自己的 `platform_device`。

**验证**：日志
```
nanosic_wn8030: RPMh ldob22 addr=0x42800 vote 3300mV+mode+enable -> 0
nanosic_wn8030: RPMh ldob23 addr=0x42900 vote 1800mV+mode+enable -> 0
```
返回 0 = 投票成功；随后 i2c 应能读到 MCU。

**驱动里的电源请求也要容错**：这两颗轨在 Linux 下没有 regulator 对象，`devm_regulator_bulk_get()` 会失败。按下面的方式处理，不要让 probe 失败：

```c
ret = devm_regulator_bulk_get(dev, ARRAY_SIZE(supply_names), supplies);
if (ret) {
    /* vendor 的 vdd(3.3V)/dvdd(1.8V) 语义与主线 vddio/dvdd 相反，先按语义接 */
    r_vdd  = devm_regulator_get_optional(dev, "vdd");    /* 3.3 V */
    r_dvdd = devm_regulator_get_optional(dev, "dvdd");   /* 1.8 V I/O */
    if (IS_ERR(r_vdd) || IS_ERR(r_dvdd)) {
        /* ★ 取不到不算错：命令行有 regulator_ignore_unused，内核不会关它们，
         *   轨保持引导程序/我们 RPMh 投票后的状态 */
        for (i…) supplies[i].consumer = NULL;
        dev_warn(dev, "no regulator objects for vendor rails, continuing unmanaged\n");
    } else {
        supplies[vddio].consumer = r_dvdd;   /* 注意：语义互换 */
        supplies[dvdd ].consumer = r_vdd;
    }
}
/* power_on/power_off 里对 NULL consumer 必须跳过（regulator_enable 对 NULL 返回 -EINVAL） */
```

**验证**：日志出现 `no regulator objects for vendor rails, continuing unmanaged` 后 probe 仍继续。

---

### 3.7 中断号来自 `irq_pin`（不是 `interrupts`）

**现象**：
```
nanosic_wn8030 5-004c: error -EINVAL: request_irq(0) 0x0 nanosic_wn8030_handler
nanosic_wn8030 5-004c: failed to request irq 0
```

**原因**：uke 的 DT 用 `irq_pin`（GPIO）描述 MCU 中断，i2c core 没能从节点里解析出 `client->irq`，所以是 0。驱动用 `IRQF_ONESHOT | IRQF_TRIGGER_RISING`（与参考实现一致，不用改）。

**改**：用 3.4 的辅助函数把 `irq_pin` 认领成输入，转成中断号，**在 i2c 客户端出现之后**写回 `client->irq`：

```c
static struct gpio_desc *uke_irq_gpio;
static int uke_irq;

/* 模块初始化里： */
uke_irq_gpio = uke_vendor_gpio("irq_pin", GPIOD_IN, "nanosic-irq");
if (uke_irq_gpio)
    uke_irq = gpiod_to_irq(uke_irq_gpio);       /* uke 实测 137 */

/* 延迟 work 里（客户端此时已存在）： */
np = of_find_compatible_node(NULL, NULL, "nanosic,803");
client = of_find_i2c_device_by_fwnode(of_fwnode_handle(np));   /* 头文件里是 inline 包装 */
of_node_put(np);
if (client) { client->irq = uke_irq; put_device(&client->dev); }
```

**注意**：`of_find_i2c_device_by_node()` 在头文件里只是 **static inline**，它展开成**已导出的** `i2c_find_device_by_fwnode()`，可以直接用；不要去找 `of_find_i2c_device_by_node` 的导出符号（不存在）。

**验证**：日志 `irq_pin -> irq 137` + `client->irq = 137`；`/proc/interrupts` 里 `msmgpio 116 Edge nanosic_wn8030_irq` 计数随按键增长。

---

### 3.8 清掉 `panel` 造成的假依赖（否则驱动永远不 probe）

**现象**：客户端设备存在（`5-004c`）、驱动也匹配了，但 `/sys/bus/i2c/devices/5-004c/driver` 始终不存在；`/sys/kernel/debug/devices_deferred` 里：
```
i2c 5-004c: deferred probe pending: i2c: wait for supplier
             /soc/qcom/mdss_mdp@ae00000/qcom,mdss_dsi_o82_36_02_0a_dualdsi_dsc_vid
```
手工 `echo 5-004c > .../bind` 返回「Resource temporarily unavailable」（= `-EPROBE_DEFER`），而且**驱动一句错误都不打印**（`dev_err_probe()` 对 `-EPROBE_DEFER` 是静默的）。

**原因**：`nanosic@4c` 节点上有一条 `panel = <三个 phandle>`，指向 DSI 屏节点。fw_devlink 把 phandle 当供应商 → 键盘要等屏幕就绪 → 屏幕在这套 initramfs 里永远不就绪（没有显示驱动，屏节点甚至不是 platform 设备）→ 永久延迟。

**改**：模块初始化里、以及一个延迟 work 里（因为 fwnode 链接是在客户端设备加入时才建立的，约 1.2 秒后），用内核自己的"供应商不存在"清理函数：

```c
#include <linux/fwnode.h>   /* fw_devlink_purge_absent_suppliers */

np = of_find_compatible_node(NULL, NULL, "nanosic,803");
for (i = 0; i < ARRAY_SIZE(props); i++) {          /* props = {"panel","vdd-supply","dvdd-supply"} */
    for (idx = 0; idx < 3; idx++) {                /* panel 有三个 phandle，全部清掉 */
        t = of_parse_phandle(np, props[i], idx);
        if (!t) break;
        fw_devlink_purge_absent_suppliers(of_fwnode_handle(t));
        of_node_put(t);
    }
}
```

同一个思路也适用于两颗电源轨的**子节点**（`regulator-pmxr2230-l22/23`）—— 它们把导轨自己的 probe 挡住了。

**注意**：`fw_devlink_purge_absent_suppliers()` 对**已经有 device** 的节点会直接返回（这是设计如此），所以对正常工作的节点调用是安全的。

**验证**：日志 `purged display supplier links` / `purged rail child supplier links`；客户端离开 deferred 列表；probe 真正跑起来。

---

### 3.9 驱动入口改成显式 `module_init/exit`

**原因**：上面这些"上电、认领引脚、清依赖"必须在 `i2c_add_driver()` **之前**完成。`module_i2c_driver()` 宏没有插入点。

**改**：

```c
static int __init nanosic_wn8030_init(void)
{
    uke_bring_up_mcu();           /* 上电(3.6) → 认领引脚(3.4) → 复位/唤醒(3.5) */
    INIT_DELAYED_WORK(&nanosic_purge_work, nanosic_purge_work_fn);
    schedule_delayed_work(&nanosic_purge_work, msecs_to_jiffies(3000));
    return i2c_add_driver(&nanosic_wn8030_driver);
}
static void __exit nanosic_wn8030_exit(void)
{
    i2c_del_driver(&nanosic_wn8030_driver);
}
module_init(nanosic_wn8030_init);
module_exit(nanosic_wn8030_exit);
/* 删掉原来的 module_i2c_driver(nanosic_wn8030_driver); */
```

延迟 work 里要**周期性重做**（本项目是 3 s 起、每 4 s 一次、共 8 轮）：既清依赖（3.8），也把中断号写回客户端（3.7）——因为这两件事都依赖"客户端设备已经出现"。

---

## 4. 平台侧必须改的另一个模块（`i2c-qcom-geni.c`）

**不改这两处，键盘驱动根本到不了 MCU。**

### 4.1 控制器 compatible

**现象**：MCU 所在的 i2c 控制器**从来没 probe**（`i2c-5` 不存在，`a8c000.i2c` 平台设备在、但没有 driver，也**不在** `devices_deferred` 里）。

**原因**：uke 的 DT 写 `compatible = "qcom,i2c-geni"`（下游命名），而主线驱动只认 `qcom,geni-i2c` / `qcom,geni-i2c-master-hub`。

**改**：

```c
static const struct of_device_id geni_i2c_dt_match[] = {
    { .compatible = "qcom,geni-i2c",             .data = &geni_i2c },
    { .compatible = "qcom,i2c-geni",             .data = &geni_i2c },  /* ★ uke */
    { .compatible = "qcom,geni-i2c-master-hub", .data = &i2c_master_hub },
    { }
};
```

### 4.2 `se-clk` → `se` 的 clkdev 别名

**现象**：控制器 probe 失败：
```
geni_i2c a8c000.i2c: error -ENOENT: Failed to get SE clk
geni_i2c a8c000.i2c: probe with driver geni_i2c failed with error -2
```

**原因**：uke 的 DT 把 SE 时钟命名为 `clock-names = "se-clk"`，而内建的 `drivers/soc/qcom/qcom-geni-se.c` 取的是 `devm_clk_get(dev, "se")`。这个公共层是 `CONFIG_QCOM_GENI_SE=y`（内建），改不了驱动源码，但可以利用一个事实：**`clk_get()` 在 DT 按名找不到时会退回 clkdev 查找**（除 `-EPROBE_DEFER` 外任何错误都退），而 `clk_register_clkdev()` 是导出的。

**改**（在 `geni_i2c_probe()` 里、`geni_se_resources_init()` 之前）：

```c
#include <linux/clkdev.h>

if (of_property_match_string(dev->of_node, "clock-names", "se") < 0) {
    struct clk *se_clk = devm_clk_get(dev, "se-clk");
    if (IS_ERR(se_clk))
        dev_warn(dev, "uke: no \"se\" clock name, and \"se-clk\" lookup failed (%ld)\n",
                 PTR_ERR(se_clk));
    else {
        dev_info(dev, "uke: registered clkdev alias \"se\" -> \"se-clk\"\n");
        clk_register_clkdev(se_clk, "se", dev_name(dev));
    }
}
```

两个 `dev_*` 日志是刻意加的：否则「别名没注册」和「公共层取不到」会产生完全一样的失败，无法区分。

### 4.3 ⛔ 不要采纳 vendor 的 1 MHz 总线频率

uke 的 DT 里有 `qcom,clk-freq-out = 1000000`（Android 就跑 1 MHz），而主线驱动只读 `clock-frequency`（节点没有）→ 默认 **100 kHz**。**实测：把驱动改成采纳 vendor 这个值后，一个字节都读不到**（`failed to set read address` / `failed to read bootloader id`），probe 完全失败。

结论：**保持 100 kHz**，vendor 的值只在日志里记录一下。若将来要提速，前置条件是**先让引脚状态真正被应用** —— 实测 `pinmux-pins` 里这几根脚始终是 `UNCLAIMED`（DT 里 `pinctrl-names = "default","sleep"` 和两组 active 引脚都是齐的，问题在"为什么没被选中"）。

---

## 5. 构建与交付

### 5.1 编译键盘模块

```sh
T=<内核源码树>          # 与目标内核同源（本项目用 kernel-source/linux-7.2.9）
O=<构建输出目录>        # 已有 .config 和 Module.symvers（本项目 out-1.17）

cp hid-nanosic-wn8030.c      $T/drivers/hid/
mkdir -p $T/include/uapi/linux
cp uapi/linux/nanosic_hinge.h $T/include/uapi/linux/     # 驱动依赖的 UAPI 头，缺了编译报 fatal error
grep -q hid-nanosic $T/drivers/hid/Makefile || echo 'obj-m += hid-nanosic-wn8030.o' >> $T/drivers/hid/Makefile

export PATH=<fedora clang bin>:$PATH
export LD_LIBRARY_PATH=<clang lib64>:<clang lib>:$LD_LIBRARY_PATH
make O=$O ARCH=arm64 LLVM=1 LOCALVERSION=-senemos-uke -j32 drivers/hid/hid-nanosic-wn8030.ko
```

**改完必须验证模块里真的有你的新代码**：

```sh
strings hid-nanosic-wn8030.ko | grep -c "irq_pin -> irq"     # 你新加的日志字串
nm -u hid-nanosic-wn8030.ko | grep -E "gpiod_to_irq|i2c_find_device_by_fwnode"
```

（本项目踩过一次：补丁打在了构建树的那份源文件上，随后被 `cp` 用工作区里未打补丁的版本覆盖，编出来还是旧模块。所以"改哪份源文件"和"从哪份 cp 到哪份"必须明确，并且用上面的字串/符号检查兜底。）

### 5.2 交付方式：换 initramfs 里的模块文件

udev/modprobe 是按**路径**加载模块的，所以做法是：**替换厂商 initramfs 里同一路径的那个模块文件**（不要额外塞一份同名的，避免歧义）。

```sh
zstd -19 -q -f i2c-qcom-geni.ko -o usr/lib/modules/<ver>/kernel/drivers/i2c/busses/i2c-qcom-geni.ko.zst
# 键盘驱动放 /hid-nanosic-wn8030.ko（根目录，模块初始化里 insmod 它）
```

### 5.3 打镜像的硬约束（本项目踩过三次黑屏）

官方 boot 镜像布局（`uke` 的 `fedora_boot.img`）：

```
0x0        – 0xFFF        4096 B    boot 头（header v3/v4，没有 page_size 字段，内核从 0x1000 开始）
0x1000     – 0x1B2B213             内核代码/数据
0x1B2B214  – 0x321A651   24,048,702 B  内嵌 initramfs 的 gzip 流
0x321A652  – 0x321A657   6 B       对齐填充
0x321A658  – 0x321A65F   8 B       __initramfs_size = 24,048,702
...
```

规则：
1. 新包必须 **≤ 24,048,702 字节**，并用零补齐到**恰好**这个长度；
2. **只能写 `[0x1B2B214, 0x321A652)`**，这段之外一个字节都不能动 —— **尤其不能清零**：把 `__initramfs_size` 清成 0，内核就什么都不解压，表现是黑屏 + 没有串口；
3. 内核解包是**循环**处理拼接压缩包的，所以自己包之后必须是**零**，不能留旧的压缩数据（否则会被当成第二个包 → `Kernel panic - not syncing: Invalid magic at start of compressed archive`）；
4. 文件必须**稠密**（非稀疏），总长与原版一致（`st_blocks*512 == st_size`）。

---

## 6. 验收标准

一次成功启动后，`dmesg` 应依次出现（时间是 uke 实测）：

```
nanosic_wn8030: vendor pins reset=ok status=ok sleep=ok
nanosic_wn8030: irq_pin -> irq 137
nanosic_wn8030: RPMh ldob22 addr=0x42800 vote 3300mV+mode+enable -> 0
nanosic_wn8030: RPMh ldob23 addr=0x42900 vote 1800mV+mode+enable -> 0
nanosic_wn8030: MCU reset/wake done, status pin = 0
nanosic_wn8030: client->irq = 137
geni_i2c a8c000.i2c: uke: registered clkdev alias "se" -> "se-clk"
nanosic_wn8030 5-004c: bootloader id 0x57 (expected 0xc8 for piano, continuing)
hid-generic 0018:15D9:00A3.0001: input: I2C HID v0.00 Keyboard [Xiaomi Keyboard]
hid-generic 0018:15D9:00A1.0002: input: I2C HID v0.00 Device   [Xiaomi Touchpad]
```

`/proc/bus/input/devices` 里应有：

```
N: Name="Xiaomi Keyboard"         H: Handlers=kbd leds eventN
N: Name="Xiaomi Keyboard Mouse"   H: Handlers=eventN
N: Name="Xiaomi Touchpad"         H: Handlers=eventN
```

并且：
- 按键有事件（`/dev/input/eventN` 有数据）
- **`dmesg | grep TX_FSM` 为空**（总线无超时）
- `ls /sys/bus/i2c/devices/5-004c/driver` 指向 `nanosic_wn8030`

---

## 7. 症状索引（先查这里）

| 症状 | 对应条目 |
|---|---|
| 驱动 `insmod` 成功但设备上没有 driver | 3.1 compatible |
| 客户端在，但 `driver` 链接始终不存在、`devices_deferred` 里有 `panel/…mdss_dsi_…` | 3.8 假依赖 |
| `bind` 返回 `Resource temporarily unavailable` 且驱动无任何报错 | 3.8（`-EPROBE_DEFER` 是静默的） |
| `failed to get reset gpio` | 3.4（vendor 引脚名） |
| pin 全部认领失败（`reset=- status=- sleep=-`） | 3.4（是不是按路径找控制器了？） |
| `status pin = 0` + 第一次 i2c 写 `-110` | 3.5（复位极性）或 3.6（没上电）—— 两者现象相同，先确认 RPMh 投票返回 0 |
| `error -EINVAL: request_irq(0)` | 3.7 中断号 |
| `unexpected bootloader id 0x57` / `-22` | 3.3 |
| `error -ENOENT: Failed to get SE clk` | 4.2 时钟别名 |
| `i2c@a8c000` 完全没 probe、也不在 deferred 列表 | 4.1 compatible |
| 改 1 MHz 后一个字节都读不到 | 4.3（回退 100 kHz） |
| 触摸板错乱 | 3.2 描述符 |
| 黑屏、无串口 | 5.3 镜像构造（`__initramfs_size` 被破坏） |

---

## 8. 实测常量（可直接抄）

### 8.1 i2c 与设备

| 项 | 值 |
|---|---|
| MCU i2c 地址 | `0x4c` |
| 控制器节点 | `/soc/qcom,qupv3_0_geni_se@ac0000/i2c@a8c000`（`reg = <0xa8c000 0x4000>`） |
| 控制器 compatible（DT） | `qcom,i2c-geni`（下游命名） |
| 控制器 clock-names（DT） | `se-clk`（下游命名，主线要 `se`） |
| vendor 总线频率属性 | `qcom,clk-freq-out = 1000000`（**不要采纳**，见 4.3） |
| 运行时实际总线频率 | 100 kHz（主线默认） |
| 从设备 DT 节点 | `…/i2c@a8c000/nanosic@4c`，`compatible = "nanosic,803"`，`reg = <0x4c>` |

### 8.2 引脚（属性值 → 引脚号；TLMM 节点活树上叫 `pinctrl@f000000`）

| 属性 | 原始值 | 引脚号 | 用途 | uke 上的有效电平 |
|---|---|---|---|---|
| `irq_pin` | `<0x16b 0x74 0x2001>` | **116** | MCU 中断（输入） | 触发沿（驱动用 RISING） |
| `reset_pin` | `<0x16b 0x7f 0x00>` | **127** | 复位 | **低有效**（低=复位，高=释放） |
| `status_pin` | `<0x16b 0x80 0x00>` | **128** | MCU 就绪（输入） | Android 实测就绪时为**高** |
| `sleep_pin` | `<0x16b 0x62 0x00>` | **98** | 睡眠 | **低=唤醒** |

### 8.3 电源轨（RPMh）

| 名称 | 用途 | cmd_db 地址 | 电压 | 消费者（Android 实测） |
|---|---|---|---|---|
| `ldob22` | 3.3 V | `0x42800` | 3300 mV | `5-004c-vdd` |
| `ldob23` | 1.8 V I/O | `0x42900` | 1800 mV | `5-004c-dvdd` |

寄存器偏移：电压 `+0x0`（单位 **mV**）、使能 `+0x4`、模式 `+0x8`；PMIC5 LDO 的 HPM 模式值 = `7`。

### 8.4 MCU 协议（与 SunUEFI `a623cfb` 交叉核对）

| 项 | 值 |
|---|---|
| 运行期寄存器 | `0x4c`，读 68 字节帧 |
| 帧同步字节 | 首字节 `& 0x7F == 0x57`（最高位可能合法置位，`0x57↔0xD7`） |
| bootloader 寄存器 / boot ID | `0x5c` / `0xC8`（piano）。uke 上该请求读回 `0x57` = 不在 bootrom |
| 命令：触摸板 / 背光 / 键盘供电 / 指示灯 | `0x21` / `0x23` / `0x25` / `0x2E` |
| 固件下载：头部 / 每包 / 代码上限 | 64 B / 503 B / `0x10000` |
| uke 变体参数 | `cmd_reg=0x4c`、`consumer_len=5`、`touchpad_len=21`、`caps_led_mask=BIT(1)`、`packed_reports=true`、`reset_ms=2`、`boot_ms=500`、`wake_ms=50`、`bl_write_ms=3`、`kbd_backlight_default=0` |
| 描述符：键盘 / uke 触摸板 / piano 触摸板 | **142 B（通用）** / **277 B** / 316 B |

### 8.5 固件（**绝不可混用**）

| 设备 | 字节 | sha256 | 版本串 |
|---|---|---|---|
| uke | 82,740 | `b17fa938cf5613dfa550179d6fc40cfbaa831d534a16a22282e2904e845fa7c4` | `XM_O81_V207-0822` |
| piano | 83,436 | `c03d6b650cb85a983359c6686d831875df10ee1206fd31afc1403baefeb7e407` | rom `OS4.0.6.0.XPYCNXM` |

固件路径：`/lib/firmware/nanosic/MCU_Upgrade.bin`（uke 的必须放在这里）。

---

## 9. 证据来源

- **uke 硬件事实**：实机 `live.dts`（从运行中的平板拉取）+ 实机 dmesg + `pinmux-pins` / `regulator_summary` / `/proc/interrupts`。
- **Android 侧对照**（同一台机器，键盘在 Android 下可用）：regulator summary 的消费者名、`/sys/kernel/debug/gpio` 的四根引脚方向与电平 —— 复位极性就是这么定下来的。
- **协议侧交叉核对**：`Project-SunUEFI` `origin/main`（`a623cfb`, 2026-11-25）的 `PianoPogoMcu.h`（寄存器/命令/帧长/`BOOT_ID 0xC8`）、`PianoPogoReport.c`（`(Frame[0]&0x7F)==0x57`）、`docs/devel/boot/uefi-console.md`（复位→500 ms→bootrom ID→下载 RAM 固件→查版本→上电→每 12 秒重发供电）。
- **参考实现**：本仓库的 `keyboard/driver/hid-nanosic-wn8030.c`（2459 行 / 81,163 字节；相对它自己的 2066 行基线实测 **+380 / −22 行**）与 `ramboot/patches/i2c-qcom-geni.c.patched`（i2c 侧三处：4.1、4.2 的改动，加 4.3 那条"只记日志"）。
- **上游当前驱动（2026-11-25 核对）**：SunUEFI 已**删除** `upstream/linux-piano` 子模块（提交 `b7e9dae8` "refactor: 删除 linux-piano 与 piano-firmware 子模块"），驱动改为仓库内的**内核补丁系列**：

  ```
  patches/linux/7.3/0206-EXTERNAL-dt-bindings-input-nanosic.patch
  patches/linux/7.3/0223-EXTERNAL-hid-nanosic-hinge-abi.patch
  patches/linux/7.3/0231-EXTERNAL-hid-nanosic-wn8030-piano.patch      ← 驱动本体（基线）
  patches/linux/7.3/0249-EXTERNAL-nanosic-tablet-mode.patch
  patches/linux/7.3/0344-LOCAL-hid-nanosic-reject-unsupported-report-requests.patch
  patches/linux/7.3/0345-LOCAL-hid-nanosic-release-full-touch-frames.patch
  patches/linux/7.3/0386-LOCAL-hid-nanosic-resume-fifo-keepalive.patch
  patches/linux/7.3/0396-LOCAL-nanosic-detachable-leds.patch
  ```

  按序号应用后得到 **2234 行 / 70,891 字节**的当前版本，已存档为 `refs/nanosic/hid-nanosic-wn8030-upstream-2026-11-25.c`（清单在 `refs/nanosic/UPSTREAM-PATCH-LIST.txt`）。**这就是本文的移植基线**；相对更早那份 2066 行版本是 **+200 / −52**，新增内容包括：**Fn 层**（右 Ctrl 当 Fn，1..0/-/= → F1..F12，带按住锁存）、**键盘背光默认值与 LED 热插拔管理**、**唤醒排空首帧 + 唤醒后恢复保活**、拒绝不支持的 report 请求、触摸板整帧释放、tablet-mode 与 hinge ABI —— 这些全部**保持上游原样**。

