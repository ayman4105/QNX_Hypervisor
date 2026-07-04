# QNX Hypervisor Devices

## Table of Contents

- Device Types Overview
- Emulated Devices
- Para-Virtualized Devices
- Pass-Through Devices
- Emulated vdev Internals
- Para-Virtualized vdev Internals
- Front-End and Back-End
- Pass-Through Memory and Interrupts
- DMA and IOMMU
- Full Comparison
- Quick Revision Notes
- Interview Questions & Answers

---

## Device Types Overview

A QNX Hypervisor guest can use three main device models:

```text
                         Guest Devices
                               |
               +---------------+---------------+
               |                               |
               v                               v
             vdev                         Pass-Through
               |
         +-----+-----+
         |           |
         v           v
     Emulated    Para-Virtualized
```

The important classification is:

```text
vdev
├── Emulated Device
└── Para-Virtualized Device

Pass-Through
└── Direct access to physical hardware
```

`vdev` means:

```text
vdev = Virtual Device
```

The models differ mainly in:

- The driver used inside the guest.
- Whether the guest knows it is virtualized.
- How I/O reaches the back-end or physical hardware.
- Performance and compatibility.
- Whether the hardware is shared, emulated, or dedicated.

---

# 1. Emulated Devices

## Core Idea

An emulated device looks like normal hardware to the guest.

The guest uses a normal hardware driver and performs normal I/O.

```text
Guest OS
   |
   v
Normal Device Driver
   |
   | Normal I/O
   v
Virtual Device Address
   |
   v
Trap
   |
   v
qvm
   |
   v
Device Emulation Code
```

The guest driver can perform:

- Memory-Mapped I/O (MMIO)
- Port I/O
- Register reads and writes
- Interrupt handling

The guest is unaware that a hypervisor exists.

```text
Guest Driver View:

"I am talking to real hardware."
```

But the real flow is:

```text
Guest Driver
     |
     | Access virtual device register
     v
Virtualization Hardware
     |
     | Detect configured access
     v
TRAP
     |
     v
Pause Guest
     |
     v
Notify qvm
     |
     v
qvm calls emulation code
     |
     v
Operation is emulated
     |
     v
Guest resumes
```

### Key Formula

```text
Normal Driver
+
Normal I/O
+
Trap
+
Software Emulation
=
Emulated vdev
```

---

## What Does Trap Mean?

A trap is a controlled transfer of execution from the guest to the virtualization handling path.

Example:

```text
Guest writes to vdev address
        |
        v
Virtualization hardware detects it
        |
        v
Guest execution pauses
        |
        v
Control goes to qvm
        |
        v
qvm handles the operation
        |
        v
Guest resumes
```

A trap is not automatically an error.

It is an intentional virtualization mechanism.

```text
ADD instruction
    -> Execute directly on CPU

Normal RAM access
    -> Execute directly

Access emulated device register
    -> Trap to qvm

Sensitive privileged operation
    -> May trap
```

---

## Pure Software Emulation

An emulated vdev does not always need real hardware underneath it.

```text
Guest Driver
     |
     v
Trap
     |
     v
qvm
     |
     v
vdev Code
     |
     v
Pure Software Behavior
```

---

## Emulation with Real Hardware Behind It

The emulation code can communicate with a QNX host process or driver.

```text
Guest Driver
     |
     v
Trap
     |
     v
qvm
     |
     v
vdev-xxx.so
     |
     | IPC
     v
QNX Host Process / Driver
     |
     v
Real Hardware
```

The guest still sees a virtual device, while the back-end can eventually control real hardware.

---

# 2. Para-Virtualized Devices

## Core Idea

A para-virtualized device uses a virtualization-aware driver inside the guest.

Instead of normal hardware I/O, the guest uses:

```text
VirtIO
```

Conceptual flow:

```text
Guest OS
   |
   v
VirtIO Front-End Driver
   |
   | VirtIO Protocol
   v
VirtQueue / Notification
   |
   v
qvm
   |
   v
VirtIO Back-End
   |
   v
Host Service / Physical Device
```

### Key Formula

```text
VirtIO Driver
+
VirtIO Protocol
+
VirtQueue
+
Back-End
=
Para-Virtualized vdev
```

---

## Guest Awareness

### Emulated Device

```text
Guest Driver:
"I think I am talking to real hardware."
```

### Para-Virtualized Device

```text
Guest Driver:
"I know this is a virtual device,
so I will use VirtIO."
```

Therefore:

```text
Emulated:
Normal Hardware Driver

Para-Virtualized:
VirtIO-Aware Driver
```

---

## VirtIO Concept

VirtIO is a standardized virtual I/O interface.

Instead of pretending that a complete hardware controller exists, the guest and back-end communicate using a virtualization-oriented protocol.

Example:

### Register-Level Emulation

```text
Write Controller Register
        |
       Trap
        |
Write Another Register
        |
       Trap
        |
Read Status
        |
       Trap
```

### VirtIO Flow

```text
Prepare Request
        |
        v
Put Request in VirtQueue
        |
        v
Notify Back-End
        |
        v
Back-End Processes Request
        |
        v
Completion Notification
```

---

## What Is a VirtQueue?

A VirtQueue is a queue-based communication structure between the guest front-end and the back-end.

```text
Guest Front-End
       |
       | Put Request
       v
   VirtQueue
       |
       | Read Request
       v
Host Back-End
```

Example:

```text
Guest:
"Read block 100"

        |
        v

VirtQueue:
[ READ BLOCK 100 ]

        |
        v

Back-End:
Processes request
        |
        v
Marks request complete
        |
        v
Guest receives notification
```

For this overview, remember:

```text
VirtQueue = Communication structure
between VirtIO front-end and back-end
```

---

## Why Para-Virtualization?

Para-virtualization avoids emulating every small behavior of a complete physical device controller.

It is commonly useful for:

- Block storage
- Networking
- Console devices
- Other high-throughput I/O

---

# 3. Pass-Through Devices

## Core Idea

With pass-through, the guest driver accesses real physical hardware through direct address mappings.

```text
Guest OS
   |
   v
Physical Device Driver
   |
   v
Guest Physical Address
   |
   v
Stage 2 Mapping
   |
   v
Host Physical Device Address
   |
   v
Real Physical Device
```

There is no software device-behavior emulation in the normal MMIO access path.

There is also no VirtIO protocol required for the direct hardware path.

### Key Formula

```text
Guest Physical Driver
+
Direct Address Mapping
+
Real Physical Hardware
=
Pass-Through Device
```

---

## Pass-Through as Bypass

A useful mental model is:

```text
Pass-Through
=
Bypass software device emulation
```

Compare:

### Emulated

```text
Guest Driver
    |
    v
Trap
    |
    v
qvm
    |
    v
Emulation Code
```

### Pass-Through

```text
Guest Driver
    |
    v
Guest Physical Address
    |
    v
Stage 2 Translation
    |
    v
Host Physical Device Address
```

---

## Exclusive Access

Normally, a passed-through physical device should be owned by only one guest.

Recommended:

```text
Guest A
   |
   v
Physical Device
```

Problematic design:

```text
Guest A -----+
             |
             +----> Same Physical Device
             |
Guest B -----+
```

Or:

```text
QNX Host ----+
             |
Guest A -----+----> Same Physical Device
```

Possible problems:

- Race conditions
- Register configuration conflicts
- Lost interrupts
- DMA corruption
- Unexpected device reset
- Undefined hardware state

Important:

```text
A pass-through device should normally have one owner.
```

If multiple guests must share one physical device, use an intermediary manager or back-end.

```text
Guest A ------+
              |
              v
        +-----------+
        | Device    |
        | Manager   |
        | / Backend |
        +-----------+
              ^
              |
Guest B ------+
              |
              v
        Physical Device
```

Communication may use:

- IPC
- VirtIO
- Shared memory
- Message passing

---

# Emulated vdev Internals

## Dynamic vdev Shared Objects

Many emulated devices are implemented as shared objects.

General form:

```text
vdev-<name>.so
```

Example guest configuration:

```text
vdev wdt-sp805
```

`qvm` derives:

```text
vdev-wdt-sp805.so
```

Conceptual load flow:

```text
.qvmconf
   |
   | vdev wdt-sp805
   v
qvm
   |
   | Build library name
   v
vdev-wdt-sp805.so
   |
   | dlopen()
   v
Loaded into qvm
```

Runtime flow:

```text
Guest Driver
     |
     | Access configured vdev address
     v
Virtualization Hardware
     |
     v
Trap
     |
     v
qvm
     |
     v
vdev-wdt-sp805.so
     |
     v
Emulate operation
     |
     v
Resume Guest
```

---

## Built-In vdevs

Not every vdev needs a separate `.so` file.

Some virtual devices are built directly into `qvm`.

Examples mentioned in the course include some:

- Interrupt controller vdevs
- Timer vdevs

```text
qvm Binary
 |
 +-- Built-In Timer vdev
 |
 +-- Built-In Interrupt Controller vdev
 |
 +-- Dynamically Loaded vdev-xxx.so
```

Even built-in vdevs can still need configuration such as:

- Address
- Interrupt number
- Device options

Remember:

```text
Built-In vdev
does NOT mean
No Configuration
```

---

# Para-Virtualized vdev Internals

Para-virtualized devices can also use shared objects.

Example:

```text
vdev virtio-blk
```

`qvm` loads:

```text
vdev-virtio-blk.so
```

Load flow:

```text
.qvmconf
   |
   | vdev virtio-blk
   v
qvm
   |
   | Build library name
   v
vdev-virtio-blk.so
   |
   | dlopen()
   v
VirtIO Back-End Loaded
```

Runtime flow:

```text
Guest VirtIO Driver
        |
        | VirtIO Operation
        v
VirtQueue / Notification
        |
        v
Virtualization Handling
        |
        v
qvm
        |
        v
vdev-virtio-xxx.so
        |
        v
Host Process / Driver / Hardware
```

Example:

```text
Linux Guest
+---------------------------+
| virtio-blk Front-End      |
+-------------+-------------+
              |
              | VirtIO
              v
+---------------------------+
| vdev-virtio-blk.so        |
| Back-End                  |
+-------------+-------------+
              |
              v
        Host Storage
```

---

# Front-End and Back-End

## Front-End

The front-end is the driver inside the guest.

```text
Front-End = Guest-Side Driver
```

Examples:

- Normal driver for an emulated device
- VirtIO driver for a para-virtualized device

---

## Back-End

The back-end is everything required on the other side to support the front-end.

```text
Guest
  |
  v
Front-End Driver
  |
  v
qvm / vdev .so
  |
  v
Host Process
  |
  v
Host Driver
  |
  v
Physical Device
```

A back-end can contain one component or many components.

Example:

```text
Front-End:
Guest virtio-net driver

Back-End:
vdev-virtio-net.so
+
Host networking service
+
Physical NIC driver
```

---

# Pass-Through Memory Mapping

Pass-through memory creates a mapping between:

1. Host Physical Address
2. Guest Physical Address
3. Mapping Length

Concept:

```text
Host Physical Address
          |
          | Stage 2 Mapping
          v
Guest Physical Address
```

Example:

```text
Host PA:
0xF0000000

Guest PA:
0x50000000

Length:
0x00100000
```

Result:

```text
Host Range:
0xF0000000 - 0xF00FFFFF

          maps to

Guest Range:
0x50000000 - 0x500FFFFF
```

Diagram:

```text
Guest Physical Address Space

0x50000000
+----------------------+
| Passed Device Memory |
+----------------------+
          |
          | Stage 2 Mapping
          v

Host Physical Address Space

0xF0000000
+----------------------+
| Real Device Memory   |
+----------------------+
```

---

# Pass-Through Interrupts

The name "pass-through interrupt" can be misleading.

A physical interrupt is still routed through host-side mechanisms before reaching the guest.

```text
Physical Device
       |
       | IRQ
       v
Host Interrupt Routing
       |
       v
Virtual Interrupt Injection
       |
       v
Guest Kernel
       |
       v
Guest Interrupt Handler
```

Important difference:

```text
Pass-Through Memory:
Direct Stage 2 mapping is the key mechanism.

Pass-Through Interrupt:
Host-side routing and injection are still involved.
```

---

# DMA and IOMMU

Pass-through becomes more complex when a device performs DMA.

## Address Problem

The guest may know:

```text
Guest Physical Address:
0x10000000
```

But the real backing memory may be:

```text
Host Physical Address:
0x90000000
```

The CPU path can use Stage 2 translation, but a DMA-capable physical device also needs correct translation and protection.

```text
Guest Driver
     |
     | Programs DMA address
     v
Physical Device
     |
     | DMA Access
     v
Which real physical memory should be accessed?
```

An IOMMU can provide:

```text
Device DMA Address
        |
        v
      IOMMU
        |
        | Translation + Protection
        v
Correct Host Physical Memory
```

Full flow:

```text
Guest Driver
     |
     | Configure DMA
     v
Physical Device
     |
     | DMA Request
     v
IOMMU
     |
     | Translate and validate
     v
Host Physical RAM
```

IOMMU benefits:

```text
DMA Address Translation
+
DMA Isolation
+
Memory Protection
```

Without proper protection, a device owned by one guest could access memory belonging to another guest or the host.

---

# Full Comparison

| Feature                    | Emulated                | Para-Virtualized                 | Pass-Through                      |
| -------------------------- | ----------------------- | -------------------------------- | --------------------------------- |
| Guest Driver               | Normal hardware driver  | VirtIO-aware driver              | Physical device driver            |
| Guest knows virtualization | No                      | Yes                              | Usually not required              |
| I/O Method                 | Normal I/O              | VirtIO                           | Direct hardware MMIO mapping      |
| Main Mechanism             | Trap + emulation        | VirtIO front-end/back-end        | Stage 2 mapping                   |
| Device Model               | Emulated behavior       | Virtualization-aware interface   | Real physical device              |
| Sharing                    | Can be mediated         | Good for virtual shared services | Normally exclusive                |
| Compatibility              | Good for legacy drivers | Requires VirtIO support          | Requires correct HW driver/config |
| Performance                | More emulation overhead | Usually efficient                | Direct-style hardware access      |

---

# Visual Summary

```text
                         DEVICE MODELS

                              Guest
                                |
            +-------------------+-------------------+
            |                   |                   |
            v                   v                   v

         EMULATED          PARA-VIRTUALIZED      PASS-THROUGH

       Normal Driver         VirtIO Driver        HW Driver
            |                    |                   |
        Normal I/O             VirtIO             MMIO
            |                    |                   |
           Trap               VirtQueue             |
            |                    |                   |
           qvm                  qvm                  |
            |                    |                   |
     vdev-device.so      vdev-virtio-xxx.so          |
            |                    |                   |
     Emulation / Host        Back-End                |
            |                    |                   |
            +--------------------+                   |
                     |                               |
                     v                               v
              Host Service / HW              Real Physical Device
```

---

# Quick Revision Notes

## Device Classification

```text
vdev
├── Emulated
└── Para-Virtualized

Pass-Through
└── Direct physical device access
```

## Emulated

```text
Normal Driver
+ Normal I/O
+ Trap
+ Software Emulation
```

Guest is:

```text
Hypervisor-Unaware
```

## Para-Virtualized

```text
VirtIO Driver
+ VirtIO
+ VirtQueue
+ Back-End
```

Guest driver is:

```text
Hypervisor-Aware
```

## Pass-Through

```text
Physical Driver
+ Direct Mapping
+ Real Hardware
```

Normally:

```text
One Device
    |
    v
One Owner
```

## Front-End / Back-End

```text
Front-End = Guest-side driver

Back-End = Host-side components supporting it
```

## Memory Pass-Through

```text
Guest PA
    |
    v
Stage 2 Translation
    |
    v
Host Device PA
```

## Interrupt Routing

```text
Device IRQ
    |
    v
Host Routing
    |
    v
Virtual IRQ
    |
    v
Guest Handler
```

## DMA

```text
DMA Device
    |
    v
IOMMU
    |
    v
Protected Host Memory
```

---

# Interview Questions & Answers

## Fundamentals

---

### Q1: What are the three device models available to a QNX Hypervisor guest?

**Answer**

The three main models are:

1. Emulated devices
2. Para-virtualized devices
3. Pass-through devices

Emulated and para-virtualized devices are both `vdev` types.

---

### Q2: What does `vdev` mean?

**Answer**

`vdev` means virtual device.

The two main vdev types discussed here are:

- Emulated vdev
- Para-virtualized vdev

Pass-through is a separate direct physical-device model.

---

### Q3: What is the main difference between an emulated device and a para-virtualized device?

**Answer**

An emulated device uses a normal hardware driver and normal I/O. The guest does not know about the hypervisor.

A para-virtualized device uses a VirtIO-aware driver and communicates through a virtualization-specific interface such as VirtIO.

---

## Emulated Devices

---

### Q4: Explain the flow of an emulated device access.

**Answer**

```text
Guest Driver
    |
    | Normal MMIO
    v
Virtual Device Address
    |
    v
Trap
    |
    v
qvm
    |
    v
vdev Emulation Code
    |
    v
Guest Resumes
```

The guest believes it is talking to real hardware.

---

### Q5: What is a trap?

**Answer**

A trap is an intentional transfer of control from guest execution to the virtualization handling path.

When the guest accesses a configured virtual device address:

1. Virtualization hardware detects the access.
2. Guest execution pauses.
3. `qvm` receives control.
4. The correct vdev code handles the operation.
5. The guest resumes.

A trap is not automatically an error.

---

### Q6: How does qvm load an emulated device implementation?

**Answer**

A configuration entry such as:

```text
vdev wdt-sp805
```

can cause `qvm` to load:

```text
vdev-wdt-sp805.so
```

The shared object contains the emulation behavior.

---

### Q7: Does every vdev require a separate `.so` file?

**Answer**

No.

Some vdevs are built into `qvm`, including some timer and interrupt-controller virtual devices.

They may still need configuration for addresses, interrupt numbers, and options.

---

### Q8: Can an emulated vdev use real hardware behind the back-end?

**Answer**

Yes.

```text
Guest Driver
    |
    v
Trap
    |
    v
qvm
    |
    v
vdev .so
    |
    | IPC
    v
Host Driver / Service
    |
    v
Real Hardware
```

The guest still sees a virtual device.

---

## Para-Virtualized Devices

---

### Q9: What makes a device para-virtualized?

**Answer**

The guest uses a virtualization-aware driver, usually through an interface such as VirtIO, instead of behaving as if it is talking to normal physical hardware registers.

---

### Q10: What is VirtIO?

**Answer**

VirtIO is a standardized virtual I/O interface between a guest front-end driver and a virtualization back-end.

Typical uses include:

- Block storage
- Networking
- Console devices

---

### Q11: What is a VirtQueue?

**Answer**

A VirtQueue is a queue-based communication structure between the VirtIO front-end and back-end.

```text
Front-End
    |
    | Add request
    v
VirtQueue
    |
    | Process request
    v
Back-End
```

---

### Q12: Why can para-virtualization be more efficient than full device emulation?

**Answer**

Because it avoids emulating every small register-level behavior of a physical device controller.

The guest and back-end communicate through a virtualization-oriented protocol instead.

---

## Front-End and Back-End

---

### Q13: What is the front-end?

**Answer**

The front-end is the driver inside the guest.

Examples:

- Normal guest driver for an emulated device
- VirtIO driver for a para-virtualized device

---

### Q14: What is the back-end?

**Answer**

The back-end is the host-side part supporting the guest front-end.

It can include:

- `vdev-*.so`
- `vdev-virtio-*.so`
- Host process
- Host driver
- Physical hardware

---

## Pass-Through Devices

---

### Q15: What is a pass-through device?

**Answer**

A pass-through device is real physical hardware mapped directly into the guest's address space.

```text
Guest Driver
    |
    v
Guest PA
    |
    v
Stage 2 Mapping
    |
    v
Host Device PA
    |
    v
Real Hardware
```

---

### Q16: Why should a pass-through device normally have one owner?

**Answer**

Because independent operating systems can overwrite the same registers, reset the device, reconfigure DMA, or conflict over interrupts.

A physical device normally needs controlled ownership.

---

### Q17: How should one physical device be shared between multiple guests?

**Answer**

Use an intermediary device manager or back-end.

```text
Guest A -----+
             |
             v
       Device Manager
             ^
             |
Guest B -----+
             |
             v
       Physical Device
```

The guests communicate with the manager using IPC, VirtIO, shared memory, or another controlled mechanism.

---

### Q18: What values are needed for a pass-through memory mapping?

**Answer**

The important values are:

1. Host physical address
2. Guest physical address
3. Mapping size

Conceptually:

```text
pass <host_pa>, <guest_pa>, <size>
```

---

## Interrupts and DMA

---

### Q19: Are pass-through interrupts completely direct from hardware to guest?

**Answer**

No.

The interrupt is still routed through host-side mechanisms before being delivered or injected into the guest.

```text
Device IRQ
    |
    v
Host Routing
    |
    v
Virtual IRQ
    |
    v
Guest Handler
```

---

### Q20: Why is DMA important with pass-through devices?

**Answer**

A DMA-capable physical device accesses memory independently of the CPU load/store path.

The guest may know guest physical addresses while real RAM uses host physical addresses.

Translation and protection are therefore important to prevent incorrect or unsafe memory access.

---

### Q21: What does an IOMMU provide?

**Answer**

An IOMMU can provide:

- DMA address translation
- DMA isolation
- Memory access protection

```text
DMA Device
    |
    v
IOMMU
    |
    v
Validated Host Memory
```

---

## Scenario-Based Questions

---

### Q22: A legacy guest OS has a normal UART driver and cannot be modified. Which model is a good candidate?

**Answer**

An emulated UART vdev.

Reason:

- The guest can keep its normal UART driver.
- It performs normal MMIO.
- The guest does not need VirtIO support.
- Accesses can be trapped and emulated.

---

### Q23: A Linux guest needs efficient virtual storage. Which model is a strong candidate?

**Answer**

A VirtIO block device.

```text
Linux virtio-blk Front-End
        |
        v
VirtQueue
        |
        v
VirtIO Back-End
```

This avoids register-level emulation of a complete storage controller.

---

### Q24: A guest needs exclusive control of a dedicated physical peripheral. Which model should you consider?

**Answer**

Pass-through is a strong candidate when:

- The device is dedicated to one guest.
- The guest has the correct physical driver.
- Register and interrupt configuration is correct.
- DMA isolation requirements are handled.

---

### Q25: Two guests accidentally use the same physical device. What can happen?

**Answer**

Possible failures include:

1. Configuration register conflicts
2. Unexpected device resets
3. DMA buffer corruption
4. Interrupt ownership problems
5. Data loss
6. Undefined hardware state

Use a managed shared-device architecture instead.

---

### Q26: Explain the complete flow when a guest accesses an emulated vdev register.

**Answer**

1. Guest driver performs normal MMIO.
2. Virtualization hardware detects the configured address.
3. Guest execution pauses.
4. `qvm` receives control.
5. `qvm` calls the correct vdev implementation.
6. The operation is emulated.
7. Guest execution resumes.

```text
Driver
  |
  v
MMIO
  |
  v
Trap
  |
  v
qvm
  |
  v
vdev Code
  |
  v
Resume Guest
```

---

### Q27: When should you choose emulation, VirtIO, or pass-through?

**Answer**

### Emulation

Choose it when:

- You need compatibility with an existing normal driver.
- The guest should remain unaware of virtualization.
- Maximum I/O performance is not the main requirement.

### VirtIO

Choose it when:

- The guest supports VirtIO.
- Efficient virtual I/O is important.
- A front-end/back-end design fits the system.

### Pass-Through

Choose it when:

- The physical device can be dedicated to one guest.
- Direct hardware control is required.
- Interrupt routing and DMA isolation are correctly designed.

---

# Final Mental Model

```text
EMULATED

Normal Driver
    |
Normal I/O
    |
Trap
    |
qvm
    |
Software Device Emulation


PARA-VIRTUALIZED

VirtIO Driver
    |
VirtQueue / VirtIO
    |
qvm
    |
VirtIO Back-End


PASS-THROUGH

Physical Driver
    |
Guest PA
    |
Stage 2 Mapping
    |
Host PA
    |
Real Device
```

# One-Line Summary

```text
Emulated = Normal driver + trapped I/O + software emulation.

Para-virtualized = VirtIO-aware driver + queues + back-end.

Pass-through = Direct guest access to dedicated physical hardware.
```