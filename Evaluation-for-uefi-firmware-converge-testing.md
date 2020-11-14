### Thoughts
* 类似于安全动态分析中的Forced Execution，IP核测试是否也可以Forced Transfer或者Forced Configuration? 大致思路就是：IP核可以看作是一个状态机，这个状态机的状态太多了，状态的变换序列也太长了，所以在系统固件中测试IP核的功能很麻烦，需要构建漫长而严格的状态变换。我们是否可以强制IP核的状态变换，直接跳转到重点关注的子状态集合？

### Useful info:
https://edk2-docs.gitbooks.io/security-advisory/

### QA

1. 相比于传统设备组合测试，硬件融合方法有什么不同和优点？
* 答: 硬件融合的作用主要在于通过I/O数据流嫁接的方式来构造新的硬件配置，并用数据流的强制连接来模拟了多个设备访问执行中可能的任务调度。这种构造是基于固件函数细粒度的嫁接和调度，相比于传统只能基于设备整体连接、整体进程切换的方法可以更全面、细致地测试固件。这里数据流嫁接的Insight是，固件和硬件中对于I/O数据流的操作往往相对独立，并且这些数据流操作在固件-硬件之间有对应性 (IO encoding/decoding) ，这些操作可以比较容易的组合、连接在一起。

2. 如何具体、直观的理解一个middle-end硬件模型的例子？
* 答：被测试的固件和硬件模型的关系是这样的：IP固件 <--> Interface adaption <--> middle-end IP模型。
硬件融合的方法主要针对真实的硬件IP测试，但可以用Qemu模拟器的硬件模型来展示一个具体被测IP的例子。比如，在Qemu\qemu\hw\usb\dev-storage.c 中usb_msd_storage_realize()是实例化U盘硬件IP的函数，其中有如下代码来在U盘中创建硬盘IP。可以看出Qemu的U盘实际上就是通过给一个SCSI硬盘IP套上Usb IO的接口IP来实现的。这里middle-end IP模型就是SCSI硬盘IP，而Usb IO IP是接口。
```
    scsi_bus_new(&s->bus, sizeof(s->bus), DEVICE(dev),
                 &usb_msd_scsi_info_storage, NULL);
    scsi_dev = scsi_bus_legacy_add_drive(&s->bus, blk, 0, !!s->removable,
                                         s->conf.bootindex, s->conf.share_rw,
                                         s->conf.rerror, s->conf.werror,
                                         dev->serial,
                                         errp);
```
硬件融合在测试这个SCSI硬盘IP的时候，会尝试interface adaption:即将Usb接口IP换成sata、serial或别的接口IP,但保证SCSI硬盘IP的固件依然可以正常工作。
现在主要的问题是，目前固件中的设备驱动和硬件模型并不是以IP的粒度来模块化，而是以完整设备的粒度来设计模块，即U盘的驱动模块和硬件模型模块都是包含UsbIO IP + SCSI硬盘IP，这两个IP的代码耦合的比较紧密，难以解耦来和别的IO IP做interface adaption。
* 另一个middle-end硬件模型的例子是RcSim中的MRC，其Interface IP对应的例子是RcSim中的ProxyIO。
### Build the Qemu:

    https://github.com/shijunjing/qemu.git
    git checkout edk2-fuzz
    cd ~/qemu/qemubuild/
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ ../qemu-fork/configure --cc=/usr/local/bin/gcc --cxx=/usr/local/bin/g++ --gcov=/usr/bin/gcov --target-list=x86_64-softmmu,i386-softmmu,x86_64-linux-user --enable-spice --enable-trace-backends=log --enable-debug --enable-gcov --prefix=../qemuinstall/ --extra-cflags=-DDEBUG_SCSI  --extra-cflags=-O0 --enable-debug
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ make help
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ make V=1 -j 4

Build the uefi q35/Ovmf platform and run into uefi shell:

    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ checkout converge
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ export WORKSPACE=$(pwd)
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ export EDK_TOOLS_PATH=$(pwd)/BaseTools
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ export CONF_PATH=$(pwd)/Conf
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -t GCC5 -a IA32 -a X64 -b NOOPT -n 5 -DDEBUG_ON_SERIAL_PORT
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -bios ~/wksp_efi/edk2-fork/Build/Ovmf3264/NOOPT_GCC5/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none -net none

Use release qemu boot uefi firmware:

    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ qemu-system-x86_64 -m 5120 -smp 1 -bios ~/wksp_efi/edk2-fork/Build/Ovmf3264/NOOPT_GCC5/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none -hda fat:/home/jshi19/wksp_efi/edk2/Build/rootfs/ -net none

Use clang build uefi firmware with Ovmf default serial port, and save serial log as serial.log file:

    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ export WORKSPACE=$(pwd)
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ export EDK_TOOLS_PATH=$(pwd)/BaseTools
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ export CONF_PATH=$(pwd)/Conf
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -t CLANG38 -a IA32 -a X64 -b NOOPT
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -bios Build/Ovmf3264/NOOPT_CLANG38/FV/OVMF.fd -debugcon file:serial.log -global isa-debugcon.iobase=0x402  -m 512 -serial mon:stdio -display none --net none
 
(for OVMF serial debug  port configure: see OvmfPkg\README)

* To toggle between QEMU monitor prompt and the serial console, use Ctrl+a, followed by typing ‘c’. To terminate QEMU, while at monitor prompt, (qemu), type ‘quit’. https://kashyapc.wordpress.com/2016/02/11/qemu-command-line-behavior-of-serial-stdio-vs-serial-monstdio/

This is a useful link for how to enable qemu SD card with option: https://lists.gnu.org/archive/html/qemu-devel/2018-05/msg06581.html

### Working notes:
* 20190316

Add the Sd and MMC drivers in the OVMF:

      diff --git a/OvmfPkg/OvmfPkgIa32X64.dsc b/OvmfPkg/OvmfPkgIa32X64.dsc
      @@ -947,3 +947,7 @@
             NULL|SecurityPkg/Library/HashInstanceLibSha512/HashInstanceLibSha512.inf
         }
       !endif
      +
      +  MdeModulePkg/Bus/Pci/SdMmcPciHcDxe/SdMmcPciHcDxe.inf
      +  MdeModulePkg/Bus/Sd/SdDxe/SdDxe.inf
      +  MdeModulePkg/Bus/Sd/EmmcDxe/EmmcDxe.inf
      diff --git a/OvmfPkg/OvmfPkgIa32X64.fdf b/OvmfPkg/OvmfPkgIa32X64.fdf
      @@ -393,6 +393,10 @@ INF  SecurityPkg/Tcg/Tcg2Config/Tcg2ConfigDxe.inf
       !endif
       !endif

      +INF  MdeModulePkg/Bus/Pci/SdMmcPciHcDxe/SdMmcPciHcDxe.inf
      +INF  MdeModulePkg/Bus/Sd/SdDxe/SdDxe.inf
      +INF  MdeModulePkg/Bus/Sd/EmmcDxe/EmmcDxe.inf
      +

Then build and boot:

      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -t CLANG38 -a IA32 -a X64 -b DEBUG -DDEBUG_ON_SERIAL_PORT
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -pflash ~/wksp_efi/edk2-fork/Build/Ovmf3264/DEBUG_CLANG38/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none --net none
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ dd if=/dev/null of=/home/jshi19/wksp_efi/edk2/Build/rootfs/sd.img bs=1M seek=16
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -pflash ~/wksp_efi/edk2-fork/Build/Ovmf3264/DEBUG_CLANG38/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none --net none -drive if=none,id=mydrive,file=/home/jshi19/wksp_efi/edk2/Build/rootfs/sd.img -device sdhci-pci,id=sdhci0 -device sd-card,id=sdcard0,drive=mydrive

The SdMmcPciHcDxe driver fails to start in the boot with below error message. Need to ask the driver owner whether it support the Qemu sdhci model.

      ... ...
      Slot[0] Base Clock Frequency: 52MHz
      BaseClkFreq 52MHz Divisor 65 ClockFreq 400Khz
      SdCardIdentification: Executing SdCardAllSendCid fails with Device Error
      InstallProtocolInterface: 716EF0D9-FF83-4F69-81E9-518BD39A8E70 7F25ED30
      SdMmcPciHcDriverBindingStart: Success End on 7F288C98
      InstallProtocolInterface: 430AC2F7-EEC6-4093-94F7-9F825A7C1C40 7F25EC18
      InstallProtocolInterface: 2145F72F-E6F1-4440-A828-59DC9AAB5F89 7F259018
      ... ...
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 --version
      QEMU emulator version 3.1.50 (v3.1.0-3158-g58f6196b1a-dirty)
      Copyright (c) 2003-2019 Fabrice Bellard and the QEMU Project developers


If use the ubuntu default qemu, the SdMmcPciHcDxe driver fails to start in the boot with a new error message.

      sudo qemu-system-x86_64 -m 5120 -smp 1 -pflash ~/wksp_efi/edk2-fork/Build/Ovmf3264/DEBUG_CLANG38/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none --net none -drive if=none,id=mydrive,file=/home/jshi19/wksp_efi/edk2/Build/rootfs/sd.img -device sdhci-pci,id=sdhci0 -device sd-card,id=sdcard0,drive=mydrive
      ... ...
      Slot[0] Base Clock Frequency: 52MHz
      BaseClkFreq 52MHz Divisor 65 ClockFreq 400Khz
      SdCardIdentification: Found a SD device at slot [0]
      SdCardSetBusMode: Switch to AccessMode 1 ClockFreq 50 BusWidth 4 fails! The Switch response is 0x0
      InstallProtocolInterface: 716EF0D9-FF83-4F69-81E9-518BD39A8E70 7F25ED30
      SdMmcPciHcDriverBindingStart: Success End on 7F288C98
      InstallProtocolInterface: 430AC2F7-EEC6-4093-94F7-9F825A7C1C40 7F25EC18
      DiscoverUserArea(): Assign new Rca = 0x0 fails with Device Error
      InstallProtocolInterface: 2145F72F-E6F1-4440-A828-59DC9AAB5F89 7F259018
      ... ...

      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ qemu-system-x86_64 --version
      QEMU emulator version 2.11.1(Debian 1:2.11+dfsg-1ubuntu7.10)
      Copyright (c) 2003-2017 Fabrice Bellard and the QEMU Project developers

* 20190320

Investigate the IDE/ATA Bus BlockIO driver: edk2\MdeModulePkg\Bus\Ata\AtaBusDxe\AtaBusDxe.inf.
consume: gEfiAtaPassThruProtocolGuid AtaPassThru->PassThru ()

BlockIO AtaBlockIoReadBlocksEx() --> BlockIoReadWrite() --> AccessAtaDevice() --> TransferAtaDevice() --> AtaDevicePassThru() --> AtaPassThru->PassThru()

only EFI encoding structure:

      typedef struct {
        ///
        /// A pointer to the sense data that was generated by the execution of the ATA
        /// command. It must be aligned to the boundary specified in the IoAlign field
        /// in the EFI_ATA_PASS_THRU_MODE structure.
        ///
        EFI_ATA_STATUS_BLOCK           *Asb;
        ///
        /// A pointer to buffer that contains the Command Data Block to send to the ATA
        /// device specified by Port and PortMultiplierPort.
        ///
        EFI_ATA_COMMAND_BLOCK          *Acb;
        ///
        /// The timeout, in 100 ns units, to use for the execution of this ATA command.
        /// A Timeout value of 0 means that this function will wait indefinitely for the
        /// ATA command to execute. If Timeout is greater than zero, then this function
        /// will return EFI_TIMEOUT if the time required to execute the ATA command is
        /// greater than Timeout.
        ///
        UINT64                         Timeout;
        ///
        /// A pointer to the data buffer to transfer between the ATA controller and the
        /// ATA device for read and bidirectional commands. For all write and non data
        /// commands where InTransferLength is 0 this field is optional and may be NULL.
        /// If this field is not NULL, then it must be aligned on the boundary specified
        /// by the IoAlign field in the EFI_ATA_PASS_THRU_MODE structure.
        ///
        VOID                           *InDataBuffer;
        ///
        /// A pointer to the data buffer to transfer between the ATA controller and the
        /// ATA device for write or bidirectional commands. For all read and non data
        /// commands where OutTransferLength is 0 this field is optional and may be NULL.
        /// If this field is not NULL, then it must be aligned on the boundary specified
        /// by the IoAlign field in the EFI_ATA_PASS_THRU_MODE structure.
        ///
        VOID                           *OutDataBuffer;
        ///
        /// On input, the size, in bytes, of InDataBuffer. On output, the number of bytes
        /// transferred between the ATA controller and the ATA device. If InTransferLength
        /// is larger than the ATA controller can handle, no data will be transferred,
        /// InTransferLength will be updated to contain the number of bytes that the ATA
        /// controller is able to transfer, and EFI_BAD_BUFFER_SIZE will be returned.
        ///
        UINT32                         InTransferLength;
        ///
        /// On Input, the size, in bytes of OutDataBuffer. On Output, the Number of bytes
        /// transferred between ATA Controller and the ATA device. If OutTransferLength is
        /// larger than the ATA controller can handle, no data will be transferred,
        /// OutTransferLength will be updated to contain the number of bytes that the ATA
        /// controller is able to transfer, and EFI_BAD_BUFFER_SIZE will be returned.
        ///
        UINT32                         OutTransferLength;
        ///
        /// Specifies the protocol used when the ATA device executes the command.
        ///
        EFI_ATA_PASS_THRU_CMD_PROTOCOL Protocol;
        ///
        /// Specifies the way in which the ATA command length is encoded.
        ///
        EFI_ATA_PASS_THRU_LENGTH       Length;
      } EFI_ATA_PASS_THRU_COMMAND_PACKET;

       EFI_ATA_PASS_THRU_COMMAND_PACKET        *Packet;
       Status = AtaPassThru->PassThru (
                          AtaPassThru,
                          AtaDevice->Port,
                          AtaDevice->PortMultiplierPort,
                          Packet,
                          Event
                          );

* 20190321

Investigate edk2\MdeModulePkg\Bus\Ata\AtaAtapiPassThru\AtaAtapiPassThru.inf

AtaPassThruPassThru() --> AtaPassThruPassThruExecute() --> AtaNonDataCommandIn()/AhciNonDataTransfer() | AtaPioDataInOut()/AhciPioTransfer() | AtaUdmaInOut()/AhciDmaTransfer()

* 20190322

Be working on enabling the converge approach in Simics as well. Run SCT in Simics X58 viper platform:

https://soco.intel.com/blogs/jshi19sBlog/2019/03/23/enable-the-device-converge-testing-approach-in-simics 

* 20190328

      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ git rm --cached -r .
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ git reset --hard
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ cd CryptoPkg/Library/OpensslLib/
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2/CryptoPkg/Library/OpensslLib$ git rm --cached -r .
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2/CryptoPkg/Library/OpensslLib$ git reset --hard
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2/CryptoPkg/Library/OpensslLib$ git submodule update --init --recursive
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2/CryptoPkg/Library/OpensslLib$ git pull --recurse-submodules
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2/CryptoPkg/Library/OpensslLib$ git submodule update --recursive
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2/CryptoPkg/Library/OpensslLib$ cd -
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ export WORKSPACE=$(pwd)
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ export EDK_TOOLS_PATH=$(pwd)/BaseTools
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ export CONF_PATH=$(pwd)/Conf
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -t CLANG38 -a IA32 -a X64 -b NOOPT -DDEBUG_ON_SERIAL_PORT
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork2$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -bios ~/wksp_efi/edk2-fork2/Build/Ovmf3264/NOOPT_CLANG38/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none -net none


* 20190330

      jshi19@ub2-uefi-b01:~/qemu/qemubuild$ rm * -r -f
      jshi19@ub2-uefi-b01:~/qemu/qemubuild$ ../qemu-fork/configure --cc=/usr/local/bin/gcc --cxx=/usr/local/bin/g++  --target-list=x86_64-softmmu,i386-softmmu,x86_64-linux-user  --prefix=../qemuinstall/ --extra-cflags=-DDEBUG_SCSI
      jshi19@ub2-uefi-b01:~/qemu/qemubuild$ make -j 4
      jshi19@ub2-uefi-b01:~/qemu/qemu-fork$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -bios ~/wksp_efi/edk2-fork2/Build/Ovmf3264/NOOPT_CLANG38/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none -net none -device edu_converge

* 20190331

Add Demo code in both edk2-fork2 and qemu-fork for how to change guest buffer values in host device model:

       qemu-fork:  8cf06960800a745f803a50e768d9e0ee53a761aa
       edk2-fork2: d09fd5a6098e83c258a39a80aee3c69eed0d2427

Run qemu with usb-storage and edu_converge devices:

      jshi19@ub2-uefi-b01:~/qemu/qemubuild$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -bios ~/wksp_efi/edk2-fork2/Build/Ovmf3264/NOOPT_CLANG38/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none -net none -device edu_converge -drive if=none,id=drive2,format=raw,file=/home/jshi19/wksp_efi/edk2/Build/rootfs/sd.img -device qemu-xhci,id=xhci -device usb-storage,drive=drive2

Then check the serial output:

      ... ...
      read offset 0x100, and val = 1
      Read Num_usb_storage_dev= 1
      Before write offset 0x100, Buffer[0]= 0xFFFFFFFF
      Before write offset 0x100, Buffer buffer address = 0x7FE4F380
      GuestOutputBufferAddress = 7fe4f380
      After write offset 0x100, Buffer[0]= 0x12345678
      ... ...


