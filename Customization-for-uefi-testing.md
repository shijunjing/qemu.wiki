### Useful info:

Build the Qemu:

    cd ~/qemu/qemubuild/
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ ../qemu-fork/configure --cc=/usr/local/bin/gcc --cxx=/usr/local/bin/g++ --gcov=/usr/bin/gcov --target-list=x86_64-softmmu,i386-softmmu,x86_64-linux-user --enable-spice --enable-trace-backends=log --enable-debug --enable-gcov --prefix=../qemuinstall/ --extra-cflags=-DDEBUG_SCSI  --extra-cflags=-O0 --enable-debug
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ make help
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ make V=1 -j 4

Build the uefi q35/Ovmf platform and run into uefi shell:

    jshi19@ub2-uefi-b01:~/wksp_efi/edk2$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -t GCC5 -a IA32 -a X64 -b NOOPT -n 5 -DDEBUG_ON_SERIAL_PORT
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -bios ~/wksp_efi/edk2/Build/Ovmf3264/NOOPT_GCC5/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none

Use release qemu boot uefi firmware:

    jshi19@ub2-uefi-b01:~/wksp_efi/edk2$ qemu-system-x86_64 -m 5120 -smp 1 -bios ~/wksp_efi/edk2/Build/Ovmf3264/NOOPT_GCC5/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none -hda fat:/home/jshi19/wksp_efi/edk2/Build/rootfs/

Use clang build uefi firmware with Ovmf default serial port, and save serial log as serial.log file:

    jshi19@ub2-uefi-b01:~/wksp_efi/edk2$ build -p OvmfPkg/OvmfPkgIa32X64.dsc -t CLANG38 -a IA32 -a X64 -b NOOPT
    jshi19@ub2-uefi-b01:~/wksp_efi/edk2$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -bios Build/Ovmf3264/NOOPT_CLANG38/FV/OVMF.fd -debugcon file:serial.log -global isa-debugcon.iobase=0x402  -m 512 -serial mon:stdio -display none --net none
 
(for OVMF serial debug  port configure: see OvmfPkg\README)

* To toggle between QEMU monitor prompt and the serial console, use Ctrl+a, followed by typing ‘c’. To terminate QEMU, while at monitor prompt, (qemu), type ‘quit’. https://kashyapc.wordpress.com/2016/02/11/qemu-command-line-behavior-of-serial-stdio-vs-serial-monstdio/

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
      jshi19@ub2-uefi-b01:~/wksp_efi/edk2-fork$ sudo /home/jshi19/qemu/qemubuild/x86_64-softmmu/qemu-system-x86_64 -m 5120 -smp 1 -pflash ~/wksp_efi/edk2-fork/Build/Ovmf3264/DEBUG_CLANG38/FV/OVMF.fd -global e1000.romfile="" -machine q35 -serial mon:stdio -display none --net none -drive if=none,id=mydrive,file=/home/jshi19/wksp_efi/edk2/Build/rootfs/sd.img -device sdhci-pci,id=sdhci0 -device sd-card,id=sdcard0,drive=mydrive

The SdMmcPciHcDxe driver fail to start in the boot with below error message. Need to ask the driver owner whether it support the Qemu sdhci model.

      SdCardIdentification: Executing SdCardAllSendCid fails with Device Error