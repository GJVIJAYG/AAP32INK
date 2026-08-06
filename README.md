# OpenWrt for Airtel / Nokia AAP321NK (Qualcomm IPQ5018)

Custom OpenWrt firmware for the **Airtel / Nokia AAP321NK** Wi-Fi 6 router powered by the Qualcomm IPQ5018 SoC.

---

## 🚀 Working Status & Resolved Issues

* **Wi-Fi 6 Fully Functional:** Dual-band wireless is operational on 2.4 GHz (IPQ5018) and 5 GHz (QCN6122 via `ath11k`) with stock board calibration.
* **Ethernet & LAN/WAN Fixed:** Port mapping and the integrated QCA8337 Gigabit switch are operational for all LAN/WAN ports.
* **Sysupgrade Resolved:** Fixed MTD partition targets for the non-standard Qualcomm dual-bank layout, enabling seamless `sysupgrade` execution without bricking or write errors.

##📦Flashing Guide
1.Short Nand Pin 2 to GND on line ```U-Boot 2016.01 (Feb 28 2025 - 03:36:47 +0000)```. This will start printing kernel logs. \n
2.Reboot device and short Nand pin 2 to GND again when you see 
```
Saving Environment to NAND
Erasing NAND...
Erasing at 0xc80000 -- 100% complete.
Writing to NAND... OK
Erasing NAND...
Erasing at 0xca0000 -- 100% complete.
Writing to NAND... OK
Erasing NAND...
```
This will take you to uboot prompt ``` IPQ5018# ``` like below
```
et:   cmbblk is stable 5
MAC0 addr:mac
PHY ID1: 0x4d
PHY ID2: 0xd0c0
MAC1 addr:mac
GMAC1:Invalid PHY ID
board_update_caldata: Unable to find slot-Id, Default CapIn/CapOut values used
, eth0, eth1
IPQ5018#
IPQ5018#
```
\n
3. At this prompt you have to execute these commands \n
To boot initram 
```
tftpboot 0x44000000 openwrt-qualcommax-ipq50xx-airtel_aap321nk-initramfs-uImage.itb
```
\n
```bootm 0x44000000```\n

4. After you are in initram to make this permanent follow these steps
5. Use ssh and transfer the factory.ubi file to tmp folder then follow commands as below (mtd18 is rootfs amd mtd19 is rootfs_1) \n
```
ubidetach -m 18
ubiformat /dev/mtd18 -y -f /tmp/openwrt-*-factory.ubi
```
\n
Before doing this do confirm your current partition from uboot and kernel logs for eg if you are using image0 or image1, from uboot when you will type printenv you will see firmware version as ```img_version0=3TN00892JJMI34
img_version1=3TN00892IJMK14``` do confirm which one is running using the kernel logs you got from step 1. For now I have been unable to change boot slot if both my slots do not contain stock OS. If both contain stock OS you can run a command ```sh``` to change boot slots from the IPQ5018# prompt\n
Once you have flashed the ubi now you need to change some env to make your router fallback to IPQ5018# prompt or you will face ```Kernel image authentication failed      BUG: failure at board/qca/arm/common/cmd_bootqca.c:1005/do_boot_signedimg()!``` error as uboot has its hardcoded bootcmd ```bootipq```.\n
7. These are the env to edit\n
```
setenv bootargs console=ttyMSM0,115200n8 bootversion=u-boot-2016.01_2402_0420 ubi.mtd=rootfs root=mtd:ubi_rootfs rootfstype=squashfs rootwait setenv bootargs console=ttyMSM0,115200n8 bootversion=u-boot-2016.01_2402_0420 ubi.mtd=rootfs root=mtd:ubi_rootfs rootfstype=squashfs rootwait
```
\n

(Yes this is garbled to make uboot fallback to IPQ prompt) \n
```
setenv bootcmd 'ubi part fs; ubi read 0x44000000 kernel; bootm 0x44000000'
```
\n
```run bootcmd``` is the command that needs to be run from either esp or manually to boot your permanent openwrt.\n







