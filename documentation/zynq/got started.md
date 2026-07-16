COM9 when my zynq connecte to UART board with usb-c 
user=pass= root 

ci_hdrc ci_hdrc.0: USB 2.0 started, EHCI 1.00
hub 1-0:1.0: USB hub found
hub 1-0:1.0: 1 port detected
<<-GTP-INFO->> GTP driver installing...
i2c /dev entries driver
IR NEC protocol handler initialized
IR RC5(x/sz) protocol handler initialized
IR RC6 protocol handler initialized
IR JVC protocol handler initialized
IR Sony protocol handler initialized
IR SANYO protocol handler initialized
IR Sharp protocol handler initialized
IR MCE Keyboard/mouse protocol handler initialized
IR XMP protocol handler initialized
cdns-wdt f8005000.watchdog: Xilinx Watchdog Timer at e083e000 with timeout 10s
EDAC MC: ECC not enabled
Xilinx Zynq CpuIdle Driver started
sdhci: Secure Digital Host Controller Interface driver
sdhci: Copyright(c) Pierre Ossman
sdhci-pltfm: SDHCI platform and OF driver helper
mmc0: SDHCI controller on e0100000.mmc [e0100000.mmc] using ADMA
ledtrig-cpu: registered to indicate activity on CPUs
usbcore: registered new interface driver usbhid
usbhid: USB HID core driver
fpga_manager fpga0: Xilinx Zynq FPGA Manager registered
NET: Registered protocol family 10
Segment Routing with IPv6
sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
NET: Registered protocol family 17
can: controller area network core (rev 20170425 abi 9)
NET: Registered protocol family 29
can: raw protocol (rev 20170425)
can: broadcast manager protocol (rev 20170425 t)
can: netlink gateway (rev 20170425) max_hops=1
Registering SWP/SWPB emulation handler
hctosys: unable to open rtc device (rtc0)
of_cfs_init
of_cfs_init: OK
ALSA device list:
  No soundcards found.
Waiting for root device /dev/mmcblk0p2...
mmc0: new high speed SDHC card at address aaaa
mmcblk0: mmc0:aaaa SD32G 29.7 GiB 
 mmcblk0: p1 p2
EXT4-fs (mmcblk0p2): couldn't mount as ext3 due to feature incompatibilities
EXT4-fs (mmcblk0p2): recovery complete
EXT4-fs (mmcblk0p2): mounted filesystem with ordered data mode. Opts: (null)
VFS: Mounted root (ext4 filesystem) on device 179:2.
devtmpfs: mounted
Freeing unused kernel memory: 1024K
systemd[1]: systemd 215 running in system mode. (+PAM +AUDIT +SELINUX +IMA +SYSVINIT +LIBCRYPTSETUP +GCRYPT +ACL +XZ -SECCOMP -APPARMOR)
systemd[1]: Detected architecture 'arm'.

Welcome to [1B][1mDebian GNU/Linux 8 (jessie)[1B][0m!

systemd[1]: Failed to insert module 'autofs4'
systemd[1]: Set hostname to <zynq>.
systemd[1]: Cannot add dependency job for unit display-manager.service, ignoring: Unit display-manager.service failed to load: No such file or directory.
systemd[1]: Starting Forward Password Requests to Wall Directory Watch.
systemd[1]: Started Forward Password Requests to Wall Directory Watch.
systemd[1]: Expecting device dev-ttyPS0.device...
         Expecting device dev-ttyPS0.device...
systemd[1]: Starting Remote File Systems (Pre).
[[1B][32m  OK  [1B][0m] Reached target Remote File Systems (Pre).
systemd[1]: Reached target Remote File Systems (Pre).
[[1B][32m  OK  [1B][0m] Reached target Encrypted Volumes.
[[1B][32m  OK  [1B][0m] Reached target Paths.
[[1B][32m  OK  [1B][0m] Reached target Swap.
         Expecting device dev-mmcblk0p1.device...
[[1B][32m  OK  [1B][0m] Created slice Root Slice.
[[1B][32m  OK  [1B][0m] Created slice User and Session Slice.
[[1B][32m  OK  [1B][0m] Listening on Delayed Shutdown Socket.
[[1B][32m  OK  [1B][0m] Listening on /dev/initctl Compatibility Named Pipe.
[[1B][32m  OK  [1B][0m] Listening on Journal Socket (/dev/log).
[[1B][32m  OK  [1B][0m] Listening on udev Control Socket.
[[1B][32m  OK  [1B][0m] Listening on udev Kernel Socket.
[[1B][32m  OK  [1B][0m] Listening on Journal Socket.
[[1B][32m  OK  [1B][0m] Created slice System Slice.
[[1B][32m  OK  [1B][0m] Created slice system-systemd\x2dfsck.slice.
[[1B][32m  OK  [1B][0m] Created slice system-getty.slice.
[[1B][32m  OK  [1B][0m] Created slice system-serial\x2dgetty.slice.
         Starting Increase datagram queue length...
         Starting Restore / save the current clock...
         Starting Load Kernel Modules...
         Starting udev Coldplug all Devices...
         Starting Create Static Device Nodes in /dev...
[[1B][32m  OK  [1B][0m] Reached target Slices.
[[1B][32m  OK  [1B][0m] Started Increase datagram queue length.
[[1B][32m  OK  [1B][0m] Started Restore / save the current clock.
[[1B][32m  OK  [1B][0m] Started Load Kernel Modules.
[[1B][32m  OK  [1B][0m] Started Create Static Device Nodes in /dev.
[[1B][32m  OK  [1B][0m] Started udev Coldplug all Devices.
         Starting udev Kernel Device Manager...
         Starting Apply Kernel Variables...
systemd-udevd[1197]: starting version 215
         Mounting Configuration File System...
[[1B][32m  OK  [1B][0m] Listening on Syslog Socket.
         Starting Journal Service...
[[1B][32m  OK  [1B][0m] Started Journal Service.
[[1B][32m  OK  [1B][0m] Mounted Configuration File System.
[[1B][32m  OK  [1B][0m] Started udev Kernel Device Manager.
[[1B][32m  OK  [1B][0m] Started Apply Kernel Variables.
[[1B][32m  OK  [1B][0m] Found device /dev/ttyPS0.
         Starting Copy rules generated while the root was ro...
         Starting LSB: Set preliminary keymap...
[[1B][32m  OK  [1B][0m] Started Copy rules generated while the root was ro.
[[1B][32m  OK  [1B][0m] Started LSB: Set preliminary keymap.
[[1B][32m  OK  [1B][0m] Found device /dev/mmcblk0p1.
         Starting File System Check on /dev/mmcblk0p1...
         Starting Remount Root and Kernel File Systems...
EXT4-fs (mmcblk0p2): re-mounted. Opts: errors=remount-ro
[[1B][32m  OK  [1B][0m] Started Remount Root and Kernel File Systems.
         Starting Load/Save Random Seed...
[[1B][32m  OK  [1B][0m] Reached target Local File Systems (Pre).
systemd-fsck[1237]: fsck.fat 3.0.27 (2014-11-12)
[[1B][32m  OK  [1B][0m] Started File System Check on /dev/mmcblk0p1.
systemd-fsck[1237]: 0x25: Dirty bit is set. Fs was not properly unmounted and some data may be corrupt.
[[1B][32m  OK  [1B][0m] Started Load/Save Random Seed.
systemd-fsck[1237]: Automatically removing dirty bit.
systemd-fsck[1237]: Performing changes.
         Mounting /boot...
systemd-fsck[1237]: /dev/mmcblk0p1: 5 files, 4238/49047 clusters
[[1B][32m  OK  [1B][0m] Mounted /boot.
[[1B][32m  OK  [1B][0m] Reached target Local File Systems.
         Starting Create Volatile Files and Directories...
[[1B][32m  OK  [1B][0m] Reached target Remote File Systems.
         Starting Trigger Flushing of Journal to Persistent Storage...
         Starting LSB: Set console font and keymap...
         Starting LSB: Raise network interfaces....
[[1B][32m  OK  [1B][0m] Started Create Volatile Files and Directories.
[[1B][32m  OK  [1B][0m] Started LSB: Set console font and keymap.
systemd-journald[1214]: Received request to flush runtime journal from PID 1
[[1B][32m  OK  [1B][0m] Started Trigger Flushing of Journal to Persistent Storage.
         Starting Update UTMP about System Boot/Shutdown...
[[1B][32m  OK  [1B][0m] Started Update UTMP about System Boot/Shutdown.
[[1B][32m  OK  [1B][0m] Started LSB: Raise network interfaces..
[[1B][32m  OK  [1B][0m] Reached target Network.
[[1B][32m  OK  [1B][0m] Reached target Network is Online.
         Starting LSB: RPC portmapper replacement...
[[1B][32m  OK  [1B][0m] Started LSB: RPC portmapper replacement.
[[1B][32m  OK  [1B][0m] Reached target RPC Port Mapper.
         Starting LSB: NFS support files common to client and server...
[[1B][1;31mFAILED[1B][0m] Failed to start LSB: NFS support files common to client and server.
See 'systemctl status nfs-common.service' for details.
[[1B][32m  OK  [1B][0m] Reached target System Initialization.
[[1B][32m  OK  [1B][0m] Listening on D-Bus System Message Bus Socket.
[[1B][32m  OK  [1B][0m] Reached target Sockets.
[[1B][32m  OK  [1B][0m] Reached target Timers.
[[1B][32m  OK  [1B][0m] Reached target Basic System.
         Starting Network Manager...
         Starting OpenBSD Secure Shell server...
         Starting Regular background program processing daemon...
[[1B][32m  OK  [1B][0m] Started Regular background program processing daemon.
         Starting /etc/rc.local Compatibility...
         Starting Login Service...
         Starting LSB: Start NTP daemon...
         Starting LSB: Brings up/down network automatically...
         Starting D-Bus System Message Bus...
[[1B][32m  OK  [1B][0m] Started D-Bus System Message Bus.
IPv6: ADDRCONF(NETDEV_UP): eth0: link is not ready
         Starting System Logging Service...
         Starting Permit User Sessions...
[[1B][32m  OK  [1B][0m] Started OpenBSD Secure Shell server.
[[1B][32m  OK  [1B][0m] Started /etc/rc.local Compatibility.
[[1B][1;31mFAILED[1B][0m] Failed to start Login Service.
See 'systemctl status systemd-logind.service' for details.
[[1B][32m  OK  [1B][0m] Started LSB: Start NTP daemon.
[[1B][32m  OK  [1B][0m] Started LSB: Brings up/down network automatically.
[[1B][32m  OK  [1B][0m] Started Permit User Sessions.
[[1B][32m  OK  [1B][0m] Started System Logging Service.
         Stopping Login Service...
[[1B][32m  OK  [1B][0m] Stopped Login Service.
         Starting Login Service...
         Starting Getty on tty1...
[[1B][32m  OK  [1B][0m] Started Getty on tty1.
         Starting Serial Getty on ttyPS0...
[[1B][32m  OK  [1B][0m] Started Serial Getty on ttyPS0.
[[1B][32m  OK  [1B][0m] Reached target Login Prompts.
[[1B][32m  OK  [1B][0m] Started Network Manager.
[[1B][32m  OK  [1B][0m] Started Login Service.
xilinx_axienet 41000000.ethernet eth0: Link is Down
[[1B][32m  OK  [1B][0m] Reached target Multi-User System.
[[1B][32m  OK  [1B][0m] Reached target Graphical Interface.
         Starting Update UTMP about System Runlevel Changes...
[[1B][32m  OK  [1B][0m] Started Update UTMP about System Runlevel Changes.


Debian GNU/Linux 8 zynq ttyPS0

zynq login:  what is the default user name password 