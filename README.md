# 🐧 Embedded Linux Mastery

<p align="center">
  <b>Master Embedded Linux from Cross-Compilation → BSP Development → Production Systems</b><br>
  A complete roadmap for Embedded Linux Engineers, BSP Developers, Robotics Engineers, and Automotive Linux Developers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Embedded_Linux-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner_to_Advanced-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Linux_BSP_&_Platform_Development-blue?style=for-the-badge" />
  <img src="https://img.shields.io/github/stars/Srivathsan98/Embedded-Linux-Mastery?style=for-the-badge" />
</p>

---

## 🧠 About

**Embedded Linux Mastery** is a structured learning system designed to help you:

✔ Understand the complete embedded Linux boot flow

✔ Master cross-compilation and toolchains

✔ Learn U-Boot, Device Tree, and Linux kernel configuration

✔ Build custom root filesystems and embedded distributions

✔ Master Yocto Project and BSP development

✔ Integrate cameras, sensors, networking, and peripherals

✔ Learn Linux driver integration and debugging

✔ Optimize boot time and power consumption

✔ Build production-ready embedded Linux systems

---

## 🗺️ Roadmap Overview

```mermaid
flowchart LR

A[Cross Compilation]
--> B[U-Boot]

B --> C[Device Tree]

C --> D[Root Filesystem]

D --> E[Kernel Build]

E --> F[Yocto Core]

F --> G[Yocto Advanced]

G --> H[I2C & SPI]

H --> I[GPIO UART CAN]

I --> J[V4L2 Camera]

J --> K[BSP Development]

K --> L[Linux Drivers]

L --> M[Boot Optimization]

M --> N[Power Management]

N --> O[Security]

O --> P[Performance Analysis]

P --> Q[OTA Updates]

Q --> R[Debugging]

R --> S[Networking]

S --> T[Production CI/CD]
```

---

## 🌐 GitHub Pages

Link to GitHub Page - https://srivathsan98.github.io/Embedded-Linux-Mastery/Embedded-Linux-Mastery-Tracker.html

---

## 📚 Learning Modules

### 🔨 Cross-Compilation & Toolchain

* GCC Toolchains
* Sysroot
* Cross Compilation
* Buildroot
* Crosstool-NG
* Remote Debugging

### 🥾 U-Boot Bootloader

* SPL
* FIT Images
* Environment Variables
* Secure Boot
* Board Porting
* Boot Flow

### 🌳 Device Tree

* DTS / DTSI / DTB
* Bindings
* Overlays
* GPIO
* Clocks
* Regulators

### 📁 Root Filesystem & Init

* BusyBox
* systemd
* Initramfs
* OverlayFS
* Read-Only RootFS
* Filesystem Layout

### ⚡ Kernel Configuration & Build

* Kconfig
* Defconfig
* Kernel Modules
* PREEMPT_RT
* Kernel Patching
* Image Formats

### 🏗️ Yocto Project — Core

* BitBake
* Layers
* Recipes
* MACHINE
* DISTRO
* SDK Generation

### 📦 Yocto Project — Advanced

* WIC Images
* Custom Distros
* SPDX
* License Compliance
* Reproducible Builds
* OTA Integration

### 🔌 Peripheral Integration — I2C & SPI

* Linux Subsystems
* Sensor Integration
* regmap
* Userspace Tools
* Device Tree Integration

### 📡 Peripheral Integration — GPIO, UART & CAN

* libgpiod
* UART
* RS232
* RS485
* SocketCAN
* CAN FD

### 🎥 V4L2 & Camera Pipeline

* V4L2
* Media Controller
* CSI-2
* DMA-BUF
* GStreamer
* Camera Drivers

### 🏗️ BSP Development

* Board Bring-Up
* Clock Tree
* DDR Initialization
* SCMI
* PMIC Integration
* SoC Enablement

### ⚙️ Linux Device Drivers

* Platform Drivers
* Interrupts
* DMA
* Runtime PM
* Memory Mapping
* Synchronization

### 🚀 Boot Time Optimization

* Bootchart
* systemd-analyze
* Kernel Optimization
* Fast Boot
* Falcon Mode

### 🔋 Power Management

* CPUFreq
* CPUIdle
* Runtime PM
* DVFS
* Thermal Framework
* Suspend/Resume

### 🔐 Secure Boot & Security

* Chain of Trust
* Verified Boot
* TrustZone
* OP-TEE
* TPM
* dm-verity

### 📊 Performance Analysis & Tracing

* perf
* ftrace
* eBPF
* bpftrace
* Trace-Cmd
* Real-Time Analysis

### 🔄 OTA Updates & Reliability

* SWUpdate
* RAUC
* Mender
* A/B Updates
* Rollback
* Watchdog

### 🧰 Debugging Embedded Systems

* OpenOCD
* GDB
* KASAN
* KGDB
* Core Dumps
* Kernel Oops Analysis

### 🌐 Networking in Embedded Linux

* TCP/IP
* MQTT
* SocketCAN
* TSN
* DDS
* SOME/IP

### 🏭 Production & CI/CD Pipeline

* Factory Programming
* Board Farms
* LAVA
* HIL Testing
* SBOM
* Release Pipelines

---

## 🛠️ Projects (Hands-On)

| Project | Level | Description |
|----------|----------|-------------|
| 🔨 Cross Compile Lab | Beginner | Build applications for ARM targets |
| 🥾 Custom U-Boot Build | Beginner | Configure and boot a custom board |
| 🌳 Device Tree Bring-Up | Beginner | Add peripherals using DT |
| 📁 Minimal RootFS | Beginner | Build BusyBox-based Linux system |
| 🏗️ Custom Yocto Layer | Intermediate | Create your own layer and recipes |
| 🔌 Sensor Integration | Intermediate | Integrate I2C/SPI devices |
| 📡 CAN Communication Stack | Intermediate | SocketCAN-based application |
| 🎥 Camera Pipeline Project | Advanced | V4L2 + GStreamer integration |
| ⚙️ Linux Driver Integration | Advanced | Platform driver development |
| 🚀 Boot Optimization Project | Advanced | Reduce boot time significantly |
| 🔄 OTA Update Framework | Expert | A/B update implementation |
| 🏭 Complete BSP Bring-Up | Expert | End-to-end board enablement |

---

## 📁 Project Structure

```bash
embedded-linux-mastery/
│
├── 01-cross-compilation/
├── 02-u-boot/
├── 03-device-tree/
├── 04-rootfs/
├── 05-kernel-build/
├── 06-yocto-core/
├── 07-yocto-advanced/
├── 08-i2c-spi/
├── 09-gpio-uart-can/
├── 10-v4l2-camera/
├── 11-bsp-development/
├── 12-linux-drivers/
├── 13-boot-optimization/
├── 14-power-management/
├── 15-security/
├── 16-performance-analysis/
├── 17-ota-updates/
├── 18-debugging/
├── 19-networking/
├── 20-production-ci/
├── projects/
└── README.md
```

---

## 🧰 Recommended Tools

| Tool | Purpose |
|--------|---------|
| Yocto Project | Embedded Linux Distribution |
| Buildroot | Embedded Build System |
| U-Boot | Bootloader |
| QEMU | Emulation |
| GDB | Debugging |
| OpenOCD | JTAG Debugging |
| perf | Performance Analysis |
| ftrace | Kernel Tracing |
| Wireshark | Network Analysis |
| can-utils | CAN Development |
| v4l2-ctl | Camera Testing |
| Yocto SDK | Cross Development |

---

## 🎯 Goals

* 🐧 Master Embedded Linux fundamentals
* ⚙️ Build and customize Linux BSPs
* 🥾 Understand the complete boot process
* 🌳 Master Device Tree and hardware integration
* 📷 Build camera and multimedia systems
* 🚗 Develop automotive and robotics platforms
* 🔍 Debug complex Linux systems
* 🏭 Deliver production-ready embedded products

---

## 📈 Progress Tracker

* [ ] Cross Compilation
* [ ] U-Boot
* [ ] Device Tree
* [ ] Root Filesystem
* [ ] Kernel Build
* [ ] Yocto Core
* [ ] Yocto Advanced
* [ ] I2C & SPI
* [ ] GPIO UART CAN
* [ ] V4L2 Camera
* [ ] BSP Development
* [ ] Linux Drivers
* [ ] Boot Optimization
* [ ] Power Management
* [ ] Security
* [ ] Performance Analysis
* [ ] OTA Updates
* [ ] Debugging
* [ ] Networking
* [ ] Production CI/CD

---

## 🏆 End Goal

By the end of this roadmap, you should be able to:

✅ Build complete Embedded Linux systems

✅ Create and maintain BSPs

✅ Integrate peripherals and cameras

✅ Develop and debug Linux drivers

✅ Optimize boot and power performance

✅ Implement secure boot and OTA systems

✅ Deploy production-grade Linux products

✅ Work as an Embedded Linux Platform Engineer

---

## 🤝 Contributing

Want to improve this roadmap?

1. Fork the repo
2. Create a branch
3. Submit a Pull Request

---

## ⭐ Support

If this helped you:

👉 Star the repo

👉 Share with others

👉 Contribute projects & improvements

---

## 📜 License

MIT License

---

<p align="center">
Built with 🐧 + ⚙️ + 🥾 + 🔧 + curiosity
</p>