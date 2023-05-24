# Welcome to the rCore-Tutorial-v3 wiki!

# ch1 branch: 
Wrong : If you use "-Clink-arg=-Tsrc/linker.ld" ,  rust-lld can still  find linker script  "src/linker-qemu.ld",  but it's better to give the exactly correct filename    
<img width="735" alt="image" src="https://github.com/OccupyMars2025/rCore-Tutorial-v3/assets/31559413/133d330c-9fd0-4313-a9bb-69990aa59b4a">

You can still use "-Clink-arg=-Tsrc/linker.ld", because "src/linker.ld" is copied from "src/linker-qemu.ld" in the build process
![image](https://github.com/OccupyMars2025/rCore-Tutorial-v3/assets/31559413/c470ca24-3ff2-49e1-a0a1-1ef0de92a856)

## How to start your OS:
after the first time you `cd os` and `make run` , you can run the following command to start your OS, you can find this command in rCore-Tutorial-v3/os/Makefile (the "run" target)
```bash
qemu-system-riscv64 \
        -machine virt \
        -nographic \
        -bios ../bootloader/rustsbi-qemu.bin \
        -device loader,file=target/riscv64gc-unknown-none-elf/release/os.bin,addr=0x80200000
```
## How to debug your OS:
1. `cd os`
`make gdbserver`
![image](https://github.com/OccupyMars2025/rCore-Tutorial-v3/assets/31559413/b5079bef-84c4-4711-b581-c579863db209)
2. open a new terminal:
`cd os`
`make gdbclient `
![image](https://github.com/OccupyMars2025/rCore-Tutorial-v3/assets/31559413/9aa85302-a749-4a50-944c-953002f86247)

# ch1 exercises:
## exercise 2: 
```shell
riscv64-unknown-elf-gcc  frame_pointer.c -fno-omit-frame-pointer -o frame_pointer  
qemu-riscv64 ./frame_pointer
```

    qemu-system-riscv64: It can be used to load a complete linux operating system image.
    qemu-riscv64: It can be used to execute program's binary directly without need of a complete operating system.
https://10x-engineers.github.io/riscv-ci-partners/Building_qemu/#:~:text=Here%20two%20types%20of%20QEMUemulators%20will%20be%20used,directly%20without%20need%20of%20a%20complete%20operating%20system.