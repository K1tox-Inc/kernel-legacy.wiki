This section outlines the technical prerequisites and the core philosophy behind the project.

## 1. No API: The Freestanding Environment

The primary goal is to operate without any existing software layers. There is no `libc`, no `malloc`, and no high-level abstractions. Every functionality must be implemented by interacting directly with the CPU and memory.

To ensure this isolation, the kernel is compiled in a **freestanding** environment using the following flags:

```bash
# Disables built-in functions and standard libraries
-ffreestanding -fno-builtin -nostdlib -nodefaultlibs

# Disables stack protection (requires kernel-side support not yet present)
-fno-stack-protector

```

> [!NOTE]
> While you can choose any language for kernel development, not all are equally "kernel-friendly." We chose **pure C** for this project. You may still encounter some C++ remnants in the Makefile or Dockerfile from early architectural experiments, but the core logic remains strictly C.

---

## 2. Architecture: i386 (x86_32)

**k1tox** targets the **Intel 32-bit (i386)** architecture. It is the ideal platform for mastering low-level concepts such as segmentation, paging, and privilege levels.

Developing a kernel is a comprehensive discipline. It requires a deep understanding of the intricate dance between hardware and software. Take your time to investigate every component, as each line of code serves as a foundation for the entire system.

---

## 3. Toolchain & Host Requirements

To build and emulate your kernel, a specific set of tools is required.


### Host Requirements

The host OS must be Linux to simplify development. Use Docker if you want to work on another OS, and if you choose Linux, use Docker to switch easily between host machines.

#### Why Linux?

Developing a kernel on a Linux host is preferred because the tools (especially QEMU and KVM) are native to the environment. If you are on another OS, Docker provides the build environment, but you will still need a way to run the i386 emulation.

* **QEMU (specifically `qemu-system-i386`)**: This is the software used to emulate the x86 hardware. It is required on your host machine to visualize the kernel output and interact with the micro-shell.
* **Docker (optional but highly recommended)**:
    -   **Portability**: Switch host machines easily without re-installing everything.
    -   **Consistency**: Everyone uses the same `gcc` and `binutils` versions.
    -   **Clean Host**: No need to install cross-compilation tools on your main OS.
* **KVM (optional)**: Recommended for better performance by using hardware virtualization.
* **clang-format (optional)**: Ensures consistent code styling.


### Cross-Compilation & Toolchain

Cross-compiling is the process of creating executable code for a platform other than the one on which the compiler is running. A common example is Android: images are compiled on a powerful host machine before being flashed onto a smartphone.

### Required Packages

| Tool | Description |
| --- | --- |
| **`binutils-i686-linux-gnu`** | Linker, assembler, and binary analysis tools. |
| **`gcc-i686-linux-gnu`** | The C cross-compiler targeting the i386 architecture. |
| **`make`** | Build automation tool. |
| **`grub2` & `xorriso**` | Tools for creating a bootable ISO image. |

> [!NOTE]
> Even though `g++-i686-linux-gnu` is present in the Dockerfile (a remnant of early experiments), the kernel is currently developed in **pure C**.

### Learning Path

We highly recommend exploring the [Linux From Scratch (LFS)](https://www.linuxfromscratch.org/) book to understand how a distribution is built before diving into the creation of your own kernel. It provides essential context on how the toolchain components interact.


## Good documentation 

-   [OSDev](https://wiki.osdev.org/Expanded_Main_Page)
-   [lfs cross compiling](https://www.linuxfromscratch.org/lfs/view/systemd/partintro/toolchaintechnotes.html)