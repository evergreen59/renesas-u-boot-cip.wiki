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

## Windows fastboot 驱动

fastboot gadget（`USB Download gadget`，VID 0x0525 / PID 0xa4a5）为 vendor-specific 类，Windows 10 无内置驱动，用 [Zadig](https://zadig.akeo.ie/) 安装 WinUSB 即可。
