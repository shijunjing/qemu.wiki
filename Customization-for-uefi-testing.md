Build the Qemu:

    cd ~/qemu/qemubuild/
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ ../qemu-fork/configure --cc=/usr/local/bin/gcc --cxx=/usr/local/bin/g++ --gcov=/usr/bin/gcov --target-list=x86_64-softmmu,i386-softmmu,x86_64-linux-user --enable-spice --enable-trace-backends=log --enable-debug --enable-gcov --prefix=../qemuinstall/ --extra-cflags=-DDEBUG_SCSI  --extra-cflags=-O0 --enable-debug
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ make help
    jshi19@ub2-uefi-b01:~/qemu/qemubuild$ make V=1 -j 4