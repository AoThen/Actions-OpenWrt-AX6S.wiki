
[获取SN对应的SSH密码](https://miwifi.dev/ssh)

准备一根网线，一头插电脑，另外一头插到路由器的LAN口

解压小米救砖工具包，打开`MIWIFIRepairTool.x86.exe`

点浏览，选[miwifi_rb03_firmware_stable_1.2.7.bin](https://github.com/AoThen/AX6S-unlock/raw/master/miwifi_rb03_firmware_stable_1.2.7.bin)，再点下一步

再选网卡，我这里是以太网1，根据实际情况选择，再点下一步

拔掉路由器电源，再按住RESET键不要松手，再插上电源，等到黄灯闪烁后再松开，救砖工具会跳出进度条，等到路由器蓝灯闪烁，则刷机成功，插拔电源重启即可。

稍等几分钟即可进小米后台了


telnet连接路由器

```bash
nvram set ssh_en=1 & nvram set uart_en=1 & nvram set boot_wait=on & nvram set bootdelay=3 & nvram set flag_try_sys1_failed=0 & nvram set flag_try_sys2_failed=1

nvram set flag_boot_rootfs=0 & nvram set "boot_fw1=run boot_rd_img;bootm"

nvram set flag_boot_success=1 & nvram commit & /etc/init.d/dropbear enable & /etc/init.d/dropbear start
```
ssh连接路由器

上传`openwrt-mediatek-mt7622-xiaomi_redmi-router-ax6s-squashfs-factory.bin`到tmp文件夹

```bash
mtd -r write /tmp/openwrt-mediatek-mt7622-xiaomi_redmi-router-ax6s-squashfs-factory.bin firmware
```

路由器会自动重启进入op，默认ip `192.168.10.1`，用户名`root`，密码`password`

上传升级更新包`sysupgrade.bin`