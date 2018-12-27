Welcome to the SSGS wiki!
# Script version 1.0
# by Khai Nguyen
# Date: 11/2/2018
==============================================================
                M A I N * M E N U
                version 1.0 (date 10/12/2018)
==============================================================
1 -  Gather System Infomation (BIOS/BMC FW, FRU, System health)
2 -  Run System Information Check with Config File (config.ini)
3 -  Run Memory StressAppTest (/test/SSGS/scripts/sat.sh)
4 -  Run HDD/SSD/NVMe SMART Check (/test/SSGS/scripts/storage/storage.sh)
5 -  Run CPU Stress Test
6 -  Run DMI FRU Editor
7 -  Run Sever Update Manager (SUM) Test (Check OOB/ProductKey , Get BIOS)
8 -  Run SMCIpmitool (coming soon /test/SSGS/scripts/SMCIpmitool.sh)
9 -  Run IPMICFG Test (Show IP/MAC , SDR, CPU/DIMM temp, SEL)
10-  Run LSIget (Check Broadcom RAID controller (3108,3008) and Drives info) (/test/SSGS/scripts/storage/lsiget
11-  Run IPMICFG to update IPMI FRU Information
12-  Run Mellanox Network Card Check
13-  Run NVIDIA Field Diagnosis

0 - Exit Program
=================================================================
11/2/2018: already verified and all below scripts are working

1 -  Gather System Infomation (BIOS/BMC FW, FRU, System health)
3 -  Run Memory StressAppTest (/test/SSGS/scripts/sat.sh)
5 -  Run CPU Stress Test
6 -  Run DMI FRU Editor
7 -  Run Sever Update Manager (SUM) Test (Check OOB/ProductKey , Get BIOS)

Roadmap: for December 2018
4 -  Run HDD/SSD/NVMe SMART Check (/test/SSGS/scripts/storage/storage.sh)
8 -  Run SMCIpmitool (coming soon /test/SSGS/scripts/SMCIpmitool.sh)
10-  Run LSIget (Check Broadcom RAID controller (3108,3008) and Drives info) (/test/SSGS/scripts/storage/lsiget
12-  Run Mellanox Network Card Check
13-  Run NVIDIA Field Diagnosis











[root@localhost SSGS]# pwd
/test/SSGS

[root@localhost SSGS]# ls
box  logs  scripts  tools


# where all scripts locate
/test/SSGS/scripts/
[root@localhost scripts]# ls
bak               ipmicfg          provision.sh_bak0826  sum.log
config-create.sh  ipmicfg_test.sh  sat.sh                sum_test.sh
cpu               lshw.log         sensor-v.log          sys-info-bak.sh
deltadental.sh    mem              service-diags.sh      sys-info-chk.sh
DMIeditor.sh      network-mlx      startup.sh            sys-info.sh
dmi.log           nvmeprov.sh      storage               test.sh
gpuprov.sh        provision.sh     sum                   try.sh


# where all logs locate
/test/SSGS/logs/

[root@localhost logs]# ls
0123456789  lshw.log         sample_output  ZM154S018395
123456789   lspci.log        sum.log        ZM154S018395.rar
backup log  S174959X8811358  -ysinfo.log    ZM166S002508


# where all firmware, and configuration (expected value) for provisioning servers
/test/SSGS/box/

[root@localhost box]# ls
box.backup  config.ini  deltadental.ini  gpu.ini  nvme.ini  simplydouble.ini


# where all tools/utitlites
/test/SSGS/tools/ 
[root@localhost tools]# ls
afulnx_26_64      isdct        showlogo
autorun.ico       issdcm       showmsg
autorun.inf       lshw.txt     showprovisioning
bit_cmd_line_x64  lsiutil      smartctl
bootutil64e       MegaCli64    SMCIPMITool
cpustr            MegaSAS.log  storagechk
createLogDir      memecc       storcli-007.0209.0000.0000-1.noarch.rpm
dmesgchk          meminfo      storcli-007.0504.0000.0000-1.noarch.rpm
fio               nvme         storcli64
getSN             nvmechk      stressapptest
hdparm            readme.txt   sum
iperf             sas3flash    sum.log
ipmicfg           sas3ircu     sum_test.sh
ipmitool          sdparm       SuperDiag_1.0.2_20170817
ipmitool_1.8.18   sg_scan      x5m


# where all script from rack team
/test/
bak           local.txt  mprime.sh  PXE080618  SSGS        startup.sh_bak_RACK
cpustress.sh  mprime     prime.txt  runfio.sh  startup.sh  stressapp.sh


