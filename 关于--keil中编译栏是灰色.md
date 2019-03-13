* 我们Keil要能编译首先要有相对应的库文件，而很多商家提供给大家的MDK都是针对某一类型号芯片（这样软件会比较小）所以我们在用原来的keil建立工程编译其他文件的时候就会显示出错，因为没有对应的库文件
# 解决方法:
  ## 下载相对应的芯片库文件（在官方或者其他地方搜相应的C51或ARM库）
  ## 把下载的库添加到自己KEIL的安装文件下面
  ## 添加环境变量：用记事本打开tools.ini，添加如下（如果只更改C51就添加C51的就行，下面有ARM的也有ARMDS得）
### [C51]
### PATH="E:\keil\C51"
### BOOK0=HLP\RELEASE_NOTES.HTM("Release Notes")
### BOOK1=HLP\GS51.PDF("uVision2 Getting Started")
### BOOK2=HLP\C51.PDF("C51 User's Guide")
### BOOK3=HLP\C51LIB.CHM("C51 Library Functions",C)
### BOOK4=HLP\A51.PDF("Assembler/Utilities")
### BOOK5=HLP\TR51.CHM("RTX51 Tiny User's Guide")
### BOOK6=HLP\DBG51.CHM("uVision2 Debug Commands")
### BOOK7=ISD51\ISD51.HTM("ISD51 In System Debugger")
### BOOK8=HLP\FlashMon.CHM("Flash Monitor")
### BOOK9=MON390\MON390.HTM("MON390: Dallas Contiguous Mode Monitor")
### TDRV0=BIN\MON51.DLL ("Keil Monitor-51 Driver")
### TDRV1=BIN\ISD51.DLL ("Keil ISD51 In-System Debugger")
### TDRV2=BIN\MON390.DLL ("MON390: Dallas Contiguous Mode")
### TDRV3=BIN\LPC2EMP.DLL ("LPC900 EPM Emulator/Programmer")
### RTOS1=RTXTINY.DLL ("RTX-51 Tiny")
### RTOS2=RTX51.DLL ("RTX-51 Full")
### Version=V7.0

## 还有PATH="E:\keil\C51"要改为自己电脑的路径
## 然后重新打开keil，就可以新建工程编译运行了.