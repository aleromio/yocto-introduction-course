# Notes — Lecture 1 homework

## Toolchain installation

I chose bootlin toolchain

- Bootlin toolchain `aarch64--glibc--stable-2024.05-1` (GCC 13.3.0, glibc)
  from https://toolchains.bootlin.com/
- Prefix is : `CROSS_COMPILE=aarch64-linux-`
- Extracted in `$HOME/toolchains/` and added to `PATH`: 

```bash
export PATH="$HOME/toolchains/aarch64--glibc--stable-2024.05-1/bin:$PATH"
```

- Host requirements: Toolchain installed in a x86_64 with Ubuntu linux  with bash, make, file, wget, tar.

## 1. Create the project

```text
Files created and located in:
hello-shared/
├── Makefile
├── main.c
├── message.c
└── message.h
```


## 2. Describe the build in a Makefile

Used Makefile provided by Iomico.


### Build commands

```bash
export CROSS_COMPILE=aarch64-linux-
make clean
make
```

The full list of reproduction and verification commands is in `commands.txt`.
The clean build log using provided script is in `build.log`.

Question: Which compiler option produces position-independent code, and why is it used for shared-library objects?

-fPIC option, a shared library can be loaded at any memory address, which is not
known at build time. `-fPIC` makes the code work at any address without being
modified, it uses relative addresses for its own code and data. One copy in memory can be shared by all programs using the library.


## 3. Cross-compile and verify the architecture

After build hello, main.o, message.o and libmessage.so are generated.

After file inspection using "file hello and file libmessage.so commands this are the outputs:

```text
aleromio@alejandro-Laptop:~/curso-yocto/workspace/yocto-introduction-course/hello-shared$ file hello 
hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, with debug_info, not stripped
```

```text
aleromio@alejandro-Laptop:~/curso-yocto/workspace/yocto-introduction-course/hello-shared$ file libmessage.so 

libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, with debug_info, not stripped
```

Both artifacts are AArch64: hello is a PIE executable and libmessage.so is a shared object.

Question: Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

Compiling generates binary for an ARM aarch64 architecture and host is x86_64. If we run the executable in the host it shows message `Exec format error`


## 4. Inspect the dynamic linkage

See readelf outputs in file readelf-outputs.txt 

- Question: Which NEEDED entry in hello records its dependency on your library?

In the output of command aarch64-linux-readelf -d hello we can see this that records it dependency on the library libmessage.so: 

```text
0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
```

- Question: Where is print_message undefined, and where is it defined?

On output from aarch64-linux-readelf -s hello we can see print_message is undefined (UND): 

```text
    6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
```

On output from aarch64-linux-readelf -s libmessage.so we can see is located in section index 11 and have size of 12 bytes:
```text
    8: 00000000000005d0    12 FUNC    GLOBAL DEFAULT   11 print_message
```

- Question: Which library supplies the C output routine used by message.c?

I see compiler optimization replaced printf to puts. In libmessage.so, puts is marked as undefined (UND), and libmessage.so lists libc.so.6 as NEEDED. This tells us puts is supplied at runtime by libc.

```text
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]

6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
```

- Question: How will the runtime dynamic loader find libmessage.so after the two files are copied to another machine?

By default the dynamic loader doesn't search the NEEDED files in the directory where executable is located, unlike in windows. It searches in RPATH/RUNPATH recorded in executable, the environment variable LD_LIBRARY_PATH and other places like default directories like /usr/lib.

When using RPATH/RUNPATH hello is linked with `-Wl,-rpath,'$ORIGIN'`, which records:

```text
0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]   
```

The loader when find this record replace $ORIGIN with the path of the directory where the executable is placed, so hello can find libmessage no matter where both files are placed, no absolute path is embedded at build time in host. 
At build time, -L. -lmessage tells the linker where to find libmessage.so on the host, not in the target, so a separate runtime mechanism is needed.

I choose $ORIGIN based RPATH/RUNPATH because is not needed to configure an environment variable at the target, it reads directly on the executable.



## Problems solved

- When I copied the makefile from template I've  got message 'Makefile:17: *** missing separator.  Stop.'

```text
aleromio@alejandro-Laptop:~/curso-yocto/workspace/yocto-introduction-course/hello-shared$ export CROSS_COMPILE=aarch64-linux-
aleromio@alejandro-Laptop:~/curso-yocto/workspace/yocto-introduction-course/hello-shared$ make
Makefile:17: *** missing separator.  Stop.
```

The problem was I had spaces instead of tabs in Makefile.

  
- readelf showed puts instead of printf. I spent some minutes looking for printf on outputs, then realized that puts was there instead of printf.


