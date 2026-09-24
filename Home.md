# renesas-u-boot-cip — MYiR RZ/G2L U-Boot 移植

将 **MYiR（米尔科技）MYC-RZG2L / MYS-RZG2L** 板级 U-Boot 支持从 MYiR 厂商 fork 移植到 **Renesas 官方 U-Boot CIP 仓库**（`v2021.10/rz` 基线）。

## 分支

| 分支 | 说明 |
|------|------|
| `feature/myir-rzg2l-support` | **移植工作分支**（默认分支），基于 `v2021.10/rz` @ `9bf02ad38d`，含全部 MYiR 板级提交 |
| `v2021.10/rz` | Renesas CIP 上游基线（只读参照，便于 diff） |

## 移植内容（按提交顺序）

| 提交 | 内容 |
|------|------|
| `d7ba331b9e` | `arm: dts:` 迁移 MYiR MYB/MYS-RZG2L 设备树 |
| `25cf96cc3f` | `arm: mach-rmobile:` 注册 `TARGET_MYC_RZG2L` / `TARGET_MYS_RZG2L` |
| `19f6856717` | `configs:` 三套 defconfig（myc-rzg2l / myc-rzg2l_ddr1gb / mys-rzg2l）+ 板级头文件 |
| `0efeda2505` | `board:` 清理 `board_usb_init()`（USB0 交 USBHS gadget 管理） |
| `c38e0c37ac` | `board:` 启用 USB gadget UMS 烧录（`ums 0 mmc 0`） |
| `b1450655` | `board:` 以太网 PHY 复位改 DTS `reset-gpios`（eth0：P44_3） |
| `950c2d11` | `configs:` 启用 fastboot（USB + UDP 双通道） |
| `14ce4f36` | `board:` USER 按键长按 >500ms 自动进 `fastboot usb 0`（serial# 由 ethaddr 生成） |
| `7d95a7b9` | `arm: dts:` 启用第二网口 eth1（alias + `eth1_pins` + `phy1@6` + `reset-gpios`=&P43 3） |
| `47249923` | `usb: gadget:` rcar USBHS 驱动补 `ep->desc` 赋值（en/disable） |
| `2df67fdc` | `usb: gadget:` fastboot `rx_bytes_expected()` 对 `ep->desc` 为空回退 `ep->maxpacket` |

## 功能要点

- **三套 defconfig**：`myc-rzg2l_defconfig`（2GB DDR）、`myc-rzg2l_ddr1gb_defconfig`（1GB）、`mys-rzg2l_defconfig`（SBC）
- **USB**：USB0 Type-C OTG（UMS / fastboot gadget，复用 USBHS 栈）；USB1 USB-A 固定 Host
- **fastboot**：`fastboot usb 0`（USB）或 `fastboot udp`（以太网，端口 5554）；eMMC flash（`FASTBOOT_FLASH_MMC_DEV=0`，缓冲 0x58000000/128MB）
- **USER 按键**：P1_0（active-low），开机长按 >500ms 自动进入 USB fastboot 等待 PC 烧录
- **双网口**：eth0（PHY@4，P44_3 复位）+ eth1（PHY@6，P43_3 复位），PHY 复位由 ravb 驱动经 DTS `reset-gpios` 管理

## 构建（macOS，aarch64-elf 工具链）

```bash
cd renesas-u-boot-cip
OSSL=$(brew --prefix openssl@3)
gmake O=../.build/myc-rzg2l ARCH=arm CROSS_COMPILE=aarch64-elf- \
  HOSTCFLAGS="-I$OSSL/include" HOSTLDFLAGS="-L$OSSL/lib" myc-rzg2l_defconfig
gmake -j12 O=../.build/myc-rzg2l ARCH=arm CROSS_COMPILE=aarch64-elf- \
  HOSTCFLAGS="-I$OSSL/include" HOSTLDFLAGS="-L$OSSL/lib" all
```

## FIP 打包与 eMMC 烧录

```bash
# TF-A（MYiR fork，PLAT=g2l）编译后打包
tools/fiptool/fiptool create --align 16 \
  --soc-fw bl31.bin --nt-fw u-boot.bin fip.bin

# 烧录到 eMMC boot0 分区（seek=256 → 0x20000）
dd if=fip.bin of=/dev/mmcblk0boot0 bs=512 seek=256; sync
```

## 已修复的上游缺陷：fastboot 大文件下载崩溃

RZ/G2L 的 USBHS gadget 驱动（`drivers/usb/gadget/rcar/mod_gadget.c`）过去不给 `usb_ep.desc` 赋值，而 fastboot 的 `rx_bytes_expected()` 会读它取 maxpacket。板端表现：

```text
"Synchronous Abort" handler, esr 0x96000010
rx_bytes_expected() @ drivers/usb/gadget/f_fastboot.c:430
  ldr x1, [x19, #56]   ; x1 = ep->desc == NULL
  ldrb w2, [x1, #4]    ; Data Abort（访问地址 0x4）→ CPU 复位
```

因为编译器把该读取**下沉到尾部分支**，只在下载**剩余 ≤ 4KB** 时才执行 —— 也就是**每次 fastboot 下载的最后几 KB 必崩**（126MB sparse 镜像必现）。PC 端的 `Write to device failed in SendBuffer() (no link)` 是**结果**（板子先崩、USB 掉线），不是原因。

修复（commit `47249923` + `2df67fdc`）：

- `usbhsg_ep_enable()` 保存 `ep->desc = desc`，`usbhsg_ep_disable()` 清 `ep->desc = NULL`（与 ci_udc / pxa25x / dwc2 / atmel / fotg210 / max3420 等驱动惯例一致；rcar 驱动与 u-boot master 均缺失，属上游潜在缺陷）
- `rx_bytes_expected()` 在 `ep->desc` 为空时回退 `ep->maxpacket`，两者皆无则返回剩余长度

> **应急替代**：UMS（`ums 0 mmc 0`）不受影响（`f_mass_storage.c` 不读 `ep->desc`），PC 上 `dd` 写裸镜像即可。

> **备注**：`fastboot flash 0:2` 的 `dev:part` 写法 U-Boot 是支持的（`part_get_info_by_dev_and_name_or_num()` → mmc 0 分区 2），与本次崩溃无关。

## Windows fastboot 驱动

fastboot gadget（`USB Download gadget`，VID 0x0525 / PID 0xa4a5）为 vendor-specific 类，Windows 10 无内置驱动，用 [Zadig](https://zadig.akeo.ie/) 安装 WinUSB 即可。
