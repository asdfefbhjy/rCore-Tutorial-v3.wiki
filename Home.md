# Welcome to the rCore-Tutorial-v3 wiki!

# ch1 branch: 
Wrong : If you use "-Clink-arg=-Tsrc/linker.ld" ,  rust-lld can still  find linker script  "src/linker-qemu.ld",  but it's better to give the exactly correct filename    
<img width="735" alt="image" src="https://github.com/OccupyMars2025/rCore-Tutorial-v3/assets/31559413/133d330c-9fd0-4313-a9bb-69990aa59b4a">

You can still use "-Clink-arg=-Tsrc/linker.ld", because "src/linker.ld" is copied from "src/linker-qemu.ld" in the build process
![image](https://github.com/OccupyMars2025/rCore-Tutorial-v3/assets/31559413/c470ca24-3ff2-49e1-a0a1-1ef0de92a856)

## How to start your OS:
after the first time you `cd os` and `make run` , you can run the following command to start your OS, you can find this command in rCore-Tutorial-v3/os/Makefile
```bash
qemu-system-riscv64 \
        -machine virt \
        -nographic \
        -bios ../bootloader/rustsbi-qemu.bin \
        -device loader,file=target/riscv64gc-unknown-none-elf/release/os.bin,addr=0x80200000
```



