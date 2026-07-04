# QNX Hypervisor Architecture

## 1. Core Idea

A **QNX Hypervisor** allows multiple operating systems to run on the same SoC or board.

Example:

```text
Without Hypervisor

[ Board 1 ] -> QNX
[ Board 2 ] -> Linux
[ Board 3 ] -> Android
```

With QNX Hypervisor:

```text
                  Same SoC / Same Board
                           |
                           v
                 QNX Hypervisor Host
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
      QNX Guest        Linux Guest      Android Guest
```

Typical automotive example:

```text
                    ARM64 SoC
                       |
                       v
               QNX Hypervisor Host
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
    QNX Guest      Linux Guest    Android Guest
    Cluster / RT       AI             IVI
```

Main reasons:

- Reduce the number of physical boards.
- Reduce hardware cost and wiring complexity.
- Separate critical and non-critical systems.
- Run different operating systems on the same processor.

---

## 2. Hypervisor vs Emulator

### Emulator

An emulator can run software built for a different CPU architecture.

Example:

```text
ARM Operating System
        |
        v
    ARM Emulator
        |
        v
   x86 Hardware
```

The emulator must translate or emulate CPU instructions.

```text
1 ARM instruction
        |
        v
Many x86 instructions
```

This makes emulation slower.

---

### Hypervisor

With a hypervisor, most guest instructions execute directly on the real CPU.

```text
Guest Instruction
        |
        v
Real CPU Execution
```

Only some sensitive operations are trapped and handled.

```text
Normal Instruction
        |
        +----> Runs directly on CPU

Privileged Instruction
Protected Address Access
SMC or similar operation
        |
        +----> Trap -> Hypervisor Handling
```

### Important Rule

If the real hardware is ARM64/AArch64, the guests must also use the compatible ARM64/AArch64 architecture.

```text
ARM64 Hardware
    |
    +-- QNX AArch64 Guest
    |
    +-- Linux AArch64 Guest
    |
    +-- Android AArch64 Guest
```

This does **not** mean the same guest image can automatically boot on every ARM64 board.

Board-specific support may still depend on:

- Kernel configuration
- Device Tree
- Drivers
- Boot configuration
- Device addresses

### Quick Comparison

| Emulator | Hypervisor |
|---|---|
| Can emulate another CPU architecture | Usually uses the same CPU architecture |
| Most instructions are emulated | Most instructions run directly |
| Higher overhead | Lower overhead |
| Useful for cross-architecture execution | Useful for virtualization and isolation |

---

## 3. Supported Guest Concept

The course architecture example shows guests such as:

```text
QNX Guest
Linux Guest
Android Guest
```

From the hypervisor point of view, Android is treated similarly to Linux because Android uses a Linux kernel.

However, from a developer point of view:

```text
Linux Userspace:
- systemd/init
- GNU/Linux tools
- Linux services

Android Userspace:
- Android Framework
- Binder IPC
- HAL
- ART
- Android System Services
- Android Applications
```

So they are similar at the kernel level, but different as complete operating-system environments.

---

## 4. QNX Hypervisor Architecture

The most important idea:

```text
QNX Hypervisor Host
=
Normal QNX Host
+
One qvm process per guest
```

Architecture:

```text
                 Guest Operating Systems

     +----------------+  +----------------+  +----------------+
     |   QNX Guest    |  |  Linux Guest   |  | Android Guest  |
     +-------^--------+  +-------^--------+  +-------^--------+
             |                   |                   |
     +-------+--------+  +-------+--------+  +-------+--------+
     |      qvm       |  |      qvm       |  |      qvm       |
     +-------^--------+  +-------^--------+  +-------^--------+
             |                   |                   |
     +-------+-------------------+-------------------+--------+
     |                    QNX Host OS                         |
     |                                                       |
     |  procnto + microkernel + process manager + drivers    |
     |  io-sock + services + normal QNX processes            |
     +---------------------------^---------------------------+
                                 |
     +---------------------------+---------------------------+
     |            CPU + RAM + Interrupts + Devices           |
     +-------------------------------------------------------+
```

### Key Rule

```text
One Guest
    =
One qvm Process
    +
One Guest Configuration File
```

Example:

```text
qvm #1 -> QNX Guest
qvm #2 -> Linux Guest
qvm #3 -> Android Guest
```

The host itself is still a normal QNX system.

It contains normal QNX components such as:

```text
procnto
microkernel
process manager
drivers
io-sock
other services
```

---

## 5. What is `qvm`?

`qvm` is the process responsible for creating and managing one virtual machine.

Conceptually:

```text
          qvm
           |
           +-- Read guest configuration
           +-- Allocate guest RAM
           +-- Configure guest memory mapping
           +-- Load guest images
           +-- Configure virtual devices
           +-- Handle selected traps
           +-- Start and manage the guest
```

If two guests are running:

```text
QNX Host
    |
    +-- qvm -> QNX Guest
    |
    +-- qvm -> Linux Guest
```

If three guests are running:

```text
QNX Host
    |
    +-- qvm -> QNX Guest
    +-- qvm -> Linux Guest
    +-- qvm -> Android Guest
```

---

## 6. Guest Configuration File

A guest VM is described using a configuration file, commonly with the `.qvmconf` extension.

Example names:

```text
qnx-rpi.qvmconf
linux-rpi.qvmconf
android.qvmconf
```

The configuration describes things such as:

```text
System name
RAM
CPU count
Kernel / boot image
RAM disk
Kernel command line
Virtual devices
Passthrough mappings
```

Conceptual example:

```text
system "linux-guest"

ram 512M

cpu
    num 2

load linux-kernel-image
load initrd-image

vdev serial

pass device-memory
```

Do not focus on memorizing the exact syntax yet. Focus on what each part means.

---

## 7. Important Configuration Concepts

### `system`

Defines the virtual machine name.

```text
system -> Guest / VM name
```

---

### `ram`

Defines how much RAM the guest should see.

```text
ram -> Guest memory size
```

Example:

```text
QNX Guest   -> 128 MB
Linux Guest -> 400 MB
```

The exact size depends on the application.

---

### `cpu`

Defines how many virtual CPUs the guest sees.

Example:

```text
Real Hardware:
8 physical CPU cores

Guest:
2 virtual CPUs
```

The guest behaves as if it is running on a 2-core system.

---

### `load`

Tells `qvm` which guest images to load.

Examples:

For QNX:

```text
QNX Boot Image
```

For Linux:

```text
Linux Kernel Image
RAM Disk Image
```

`qvm` loads the files according to the configuration.

---

### `vdev`

Defines a virtual device.

Examples:

```text
Virtual Serial Port
Virtual Network Device
Virtual Block Device
Virtual Timer
Virtual Interrupt Controller
```

Mental model:

```text
Guest Driver
     |
     v
Virtual Device
     |
     v
Hypervisor / Host Side
```

---

### `pass`

Creates a direct mapping between a host physical address and the guest physical address space.

Example:

```text
Real Device Memory
Host Physical Address
        |
        v
Passthrough Mapping
        |
        v
Guest Physical Address
```

The guest can then access the mapped region directly.

Quick difference:

```text
vdev
Guest -> Virtual Device -> Hypervisor / Host

pass
Guest -> Direct Mapping -> Real Device Memory
```

---

## 8. How Guest Code Executes

Most guest instructions run directly on the CPU.

```text
Guest Application
        |
        v
Guest OS
        |
        v
Real CPU
```

Some sensitive operations cause traps.

```text
Guest Operation
        |
        +-- Normal? ----------> Execute on CPU
        |
        +-- Sensitive? -------> Trap to Hypervisor Handling
```

This is why a hypervisor has much less overhead than full CPU emulation.

---

## 9. Memory Address Translation

This is one of the most important parts of the architecture.

### Normal OS Without Hypervisor

```text
Application Virtual Address
            |
            v
      OS Page Tables
            |
            v
     Physical Address
            |
            v
         Real RAM
```

---

### Guest OS Under Hypervisor

There are two translations.

```text
Application Virtual Address
            |
            v
     Guest OS Mapping
        Stage 1
            |
            v
 Guest Physical Address
        ARM: IPA
            |
            v
 Hypervisor Mapping
        Stage 2
            |
            v
  Host Physical Address
            |
            v
          Real RAM
```

### Stage 1

Managed by the guest OS.

```text
Guest Virtual Address
        ->
Guest Physical Address
```

### Stage 2

Configured by the hypervisor/qvm.

```text
Guest Physical Address
        ->
Host Physical Address
```

On ARM systems:

```text
Stage 2 Page Tables
```

On x86 systems, the equivalent concept uses extended page tables.

---

## 10. Guest Physical vs Host Physical Address

The guest thinks it owns physical RAM.

Example:

```text
Guest View

0x00000000
0x00001000
0x00002000
0x00003000
```

But the actual RAM may exist somewhere else in the host physical address space.

Example mapping:

```text
Guest Physical         Host Physical

0x00000000  -------->  0x90000000
0x00001000  -------->  0xA2000000
0x00002000  -------->  0x85000000
```

The guest does not need to know the real host addresses.

The MMU performs the translation.

---

## 11. Guest RAM Can Look Contiguous

The guest can see contiguous RAM:

```text
Guest Physical Memory

+----------------------+
| Page 0               |
| Page 1               |
| Page 2               |
| Page 3               |
+----------------------+
```

But on the host, those pages may be located in different physical regions.

```text
Host Physical Memory

+---------+      +---------+      +---------+
| Page 2  |      | Page 0  |      | Page 3  |
+---------+      +---------+      +---------+
      \               |                 /
       \              |                /
        +-------------+---------------+
                      |
                      v
             Stage 2 Mapping
                      |
                      v
             Contiguous Guest View
```

The MMU hides the host fragmentation from the guest.

---

## 12. How qvm Creates Guest RAM

Flow:

```text
qvm starts
    |
    v
Reads .qvmconf
    |
    v
Finds RAM configuration
    |
    v
Requests memory from QNX Process Manager
    |
    v
Host allocates physical memory
    |
    v
qvm creates Stage 2 mappings
    |
    v
Guest sees its own physical RAM
```

This means:

```text
ram 512M
```

Conceptually means:

```text
Allocate host memory
        +
Create guest-to-host mapping
        =
Guest sees 512 MB RAM
```

---

## 13. Memory Isolation

Each guest receives only its configured address space.

Example:

```text
Host Physical RAM
|
+-- QNX Host Memory
|
+-- QNX Guest Memory
|
+-- Linux Guest Memory
|
+-- Android Guest Memory
|
+-- Shared / Reserved Regions
```

A guest cannot normally access memory outside its configured mappings.

```text
Android Guest
    |
    +-- Access Android RAM        -> Allowed
    |
    +-- Access QNX Guest RAM      -> Not mapped / blocked
```

This isolation is very important in mixed-criticality systems.

Example:

```text
Android IVI Crash
        |
        X
        |
QNX Cluster Memory

The Android guest should not be able to corrupt the QNX guest memory.
```

---

## 14. Host RAM is Still Limited

Guest RAM comes from real physical RAM.

Example:

```text
Board RAM = 8 GB

+-------------------------+
| QNX Host                |
+-------------------------+
| Android Guest           |
+-------------------------+
| Linux AI Guest          |
+-------------------------+
| QNX Cluster Guest       |
+-------------------------+
| Shared / Reserved RAM   |
+-------------------------+
| Free RAM                |
+-------------------------+
```

You cannot allocate unlimited guest memory.

You must consider:

```text
Total Physical RAM
    -
QNX Host memory
    -
Drivers and services
    -
qvm processes
    -
Guest RAM
    -
Shared/reserved memory
```

---

## 15. RAM Memory is Zero-Filled

When `qvm` requests normal guest RAM, the memory is zero-filled before use.

Concept:

```text
Old Physical Memory Content
            |
            v
        Zero Fill
            |
            v
      Give RAM to Guest
```

Why?

- Security
- Isolation
- Avoid leaking old data

Trade-off:

```text
Larger guest RAM
        ->
More memory to clear
        ->
Possible additional startup time
```

---

## 16. RAM vs Passthrough

### RAM

```text
qvm requests memory
        |
        v
Host allocates memory
        |
        v
Memory is zero-filled
        |
        v
Stage 2 mapping created
        |
        v
Guest uses it as RAM
```

### Passthrough

```text
Existing Host / Device Memory
        |
        v
Direct Address Mapping
        |
        v
Guest Physical Address
```

Quick comparison:

| RAM | Passthrough |
|---|---|
| New guest memory allocation | Maps an existing region |
| Used as guest RAM | Often used for device memory |
| Zero-filled | Not treated like newly allocated RAM |
| Managed through guest memory allocation flow | Provides direct mapping |

---

## 17. Unity Guest

Normally:

```text
Guest Physical Address != Host Physical Address
```

Example:

```text
Guest PA 0x10000000
        |
        v
Host PA  0x90000000
```

A **Unity Guest** uses one-to-one address mapping.

```text
Guest PA 0x10000000
        |
        v
Host PA  0x10000000
```

The MMU is still involved, but the addresses are identical.

Unity guests are useful in special situations, especially in some systems without an IOMMU.

They are not the normal/default guest model.

---

## 18. HyperNova Cockpit Example

A possible mental model for the project:

```text
                      NXP ARM64 SoC
                            |
                            v
                   QNX Hypervisor Host
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
     QNX Guest         Linux Guest       Android Guest
      Cluster              AI                 IVI
          |                 |                 |
      Real-Time        AI Services       UI / Media
      Display Data     Local Models      Apps / Touch
```

Each guest:

```text
Guest
  |
  +-- Has its own qvm process
  |
  +-- Has its own .qvmconf file
  |
  +-- Has configured RAM
  |
  +-- Has configured vCPUs
  |
  +-- Loads its own OS image
  |
  +-- Uses virtual or passthrough devices
```

Memory view:

```text
                    Host Physical RAM

+---------------------------------------------------------+
| QNX Host | QNX Guest | Linux AI | Android | Shared RAM |
+---------------------------------------------------------+

           ^             ^           ^
           |             |           |
        Stage 2       Stage 2     Stage 2
           |             |           |
           v             v           v

      QNX Guest      Linux Guest  Android Guest
      Physical RAM   Physical RAM Physical RAM
```

---

# Final Architecture Flow

```text
Power ON
   |
   v
QNX Host Boots
   |
   v
Normal QNX Services Start
   |
   v
qvm Process Starts for a Guest
   |
   v
qvm Reads .qvmconf
   |
   +-- Allocate RAM
   |
   +-- Configure vCPUs
   |
   +-- Load Guest Kernel / Image
   |
   +-- Create Stage 2 Mapping
   |
   +-- Configure vdevs
   |
   +-- Configure passthrough mappings
   |
   v
Guest OS Boots
   |
   v
Most Guest Instructions Run Directly on Real CPU
   |
   +-- Sensitive Operations -> Trap / Hypervisor Handling
```

---

# Quick Review Questions

## Q1: What is the main purpose of a hypervisor?

To run multiple operating systems on the same physical hardware while providing isolation and controlled resource sharing.

---

## Q2: Why must an ARM64 hypervisor guest normally be ARM64?

Because most guest instructions execute directly on the real CPU instead of being fully emulated.

---

## Q3: What is the QNX Hypervisor host?

A normal QNX system together with the `qvm` processes used to manage the guests.

---

## Q4: How many qvm processes are needed?

Normally:

```text
One Guest = One qvm Process
```

---

## Q5: What does the `.qvmconf` file describe?

It describes the VM configuration, such as:

- RAM
- CPUs
- Guest images
- Kernel command line
- Virtual devices
- Passthrough mappings

---

## Q6: What is Stage 1 translation?

```text
Guest Virtual Address
        ->
Guest Physical Address
```

Managed by the guest OS.

---

## Q7: What is Stage 2 translation?

```text
Guest Physical Address
        ->
Host Physical Address
```

Configured by the virtualization layer/qvm.

---

## Q8: What is the difference between `vdev` and `pass`?

```text
vdev
= Virtual device

pass
= Direct mapping to existing host/device memory
```

---

## Q9: Can a guest access all host RAM?

No.

The guest can access only regions mapped into its guest physical address space.

---

## Q10: What is a Unity Guest?

A guest where:

```text
Guest Physical Address = Host Physical Address
```

It uses one-to-one mapping and is used for special cases.

---

# One-Line Memory Model

```text
Guest App VA
   ->
Guest OS Stage 1
   ->
Guest Physical Address / IPA
   ->
Hypervisor Stage 2
   ->
Host Physical Address
   ->
Real RAM
```

# One-Line Hypervisor Model

```text
QNX Hypervisor = Normal QNX Host + One qvm Process per Guest
```

# One-Line Guest Startup Model

```text
qvm + .qvmconf + Guest Image = Running Virtual Machine
```
