---
theme: seriph
background: https://images.unsplash.com/photo-1506399558188-acca6f8cbf41?ixid=M3w4Mzc5NDJ8MHwxfGFsbHx8fHx8fHx8fDE3NjU4NjQ3OTZ8&ixlib=rb-4.1.0&w=1920&h=1080&fit=crop&q=90
title: Piraeus LINSTOR - Kubernetes Storage
info: |
  ## Piraeus LINSTOR
  Kernel-Level Block Storage Replication for Kubernetes

  A CNCF Sandbox Project
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Piraeus LINSTOR

## Kernel-Level Block Storage for Kubernetes

<div class="pt-12">
  <span class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    CNCF Sandbox Project | 25+ Years of DRBD Heritage
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <a href="https://github.com/piraeusdatastore/piraeus-operator" target="_blank" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon-logo-github />
  </a>
</div>

<!--
DRBD has been part of the Linux kernel for 15 years. Piraeus LINSTOR brings that same kernel-level reliability to Kubernetes storage - proven technology, not experimental.
-->

---
transition: fade-out
layout: image-right
image: https://images.unsplash.com/photo-1644088379091-d574269d422f?ixid=M3w4Mzc5NDJ8MHwxfGFsbHx8fHx8fHx8fDE3NjU4NjQ3OTd8&ixlib=rb-4.1.0&w=1920&h=1080&fit=crop&q=90
---

# What is Piraeus LINSTOR?

<v-clicks>

- **LINSTOR** - Storage management system orchestrating LVM/ZFS + DRBD replication

- **DRBD** - Kernel-level data replication (in Linux kernel since 2010)

- **Piraeus** - Kubernetes-native wrapper with Operator + CSI driver

</v-clicks>

<div v-click class="mt-8 p-4 bg-blue-500 bg-opacity-20 rounded-lg">

**The Stack:**
```
Piraeus (K8s Integration)
    ↓
LINSTOR (Orchestration)
    ↓
DRBD (Kernel Replication)
```

</div>

<!--
Photo by Conny Schneider on Unsplash
-->

---
layout: two-cols
layoutClass: gap-8
---

# The Technology Stack

```mermaid {scale: 0.45}
graph TB
    subgraph K8s["Kubernetes"]
        A[PVC] --> B[CSI] --> C[Controller]
    end

    subgraph L["LINSTOR"]
        C --> D[Satellites]
    end

    subgraph S["Storage"]
        D --> E[LVM/ZFS] --> F[DRBD]
    end

    style A fill:#326ce5
    style C fill:#ff6b35
    style F fill:#2ecc71
```

::right::

<div class="mt-8">

## Key Insight

<v-clicks>

- **Control plane** and **data plane** are separate

- LINSTOR can be updated/restarted without interrupting data access

- Data remains in standard **LVM/ZFS volumes**

- Any Linux admin can recover data even without LINSTOR

</v-clicks>

</div>

---
layout: center
class: text-center
---

# Performance That Matters

<div class="grid grid-cols-3 gap-8 mt-12">

<div v-click class="p-6 bg-green-500 bg-opacity-20 rounded-xl">
  <div class="text-5xl font-bold text-green-400">182%</div>
  <div class="mt-2 text-sm opacity-75">Higher throughput vs Ceph</div>
</div>

<div v-click class="p-6 bg-blue-500 bg-opacity-20 rounded-xl">
  <div class="text-5xl font-bold text-blue-400">1.5M</div>
  <div class="mt-2 text-sm opacity-75">IOPS (4K random reads)</div>
</div>

<div v-click class="p-6 bg-purple-500 bg-opacity-20 rounded-xl">
  <div class="text-5xl font-bold text-purple-400">34%</div>
  <div class="mt-2 text-sm opacity-75">Less CPU consumption</div>
</div>

</div>

<div v-click class="mt-12 text-xl opacity-75">
  "Near-native disk latency for database workloads"
</div>

<!--
Where Ceph calculates placement across a distributed object store, LINSTOR simply mirrors data at the kernel level. The result: up to 182% better throughput and near-native disk latency.
-->

---
transition: slide-up
background: https://images.unsplash.com/photo-1753989238513-a493ac80b197?ixid=M3w4Mzc5NDJ8MHwxfGFsbHx8fHx8fHx8fDE3NjU4NjQ3OTh8&ixlib=rb-4.1.0&w=1920&h=1080&fit=crop&q=90
class: text-center
---

# Why Kernel-Level Performance?

<div class="grid grid-cols-2 gap-8 mt-8">

<div v-click class="bg-black bg-opacity-60 p-4 rounded-xl">

### Traditional Userspace Storage

```mermaid {scale: 0.45, theme: 'dark'}
graph TB
    A[App Write] --> B[Filesystem]
    B --> C[Userspace Daemon]
    C --> D[Calculate Placement]
    D --> E[Network Transfer]
    E --> F[Local Disk]

    style C fill:#e74c3c
    style D fill:#e74c3c
```

<div class="text-red-400 mt-2 text-sm">Multiple context switches + overhead</div>

</div>

<div v-click class="bg-black bg-opacity-60 p-4 rounded-xl">

### DRBD Kernel-Level

```mermaid {scale: 0.45, theme: 'dark'}
graph TB
    A[App Write] --> B[Filesystem]
    B --> C[DRBD Kernel]
    C --> D[Local + Network]
    D --> E[Ack]

    style C fill:#2ecc71
```

<div class="text-green-400 mt-2 text-sm">Direct kernel path - no userspace overhead</div>

</div>

</div>

<!--
Photo by Isaac Maffeis on Unsplash
-->

---
layout: two-cols
layoutClass: gap-8
---

# Core Features

<v-clicks>

### Storage Backends
- LVM (thick and thin)
- ZFS datasets
- LUKS encryption
- NVMe-oF support

### Replication Protocols
- **Protocol A** - Async (lowest latency)
- **Protocol B** - Semi-sync
- **Protocol C** - Sync (zero data loss) *default*

### High Availability
- Quorum-based split-brain prevention
- 3+ nodes (3rd can be diskless tiebreaker)
- DRBD Proxy for disaster recovery

</v-clicks>

::right::

<div class="mt-4">

### Volume Capabilities

<div class="text-sm">

- **2-8 replicas** per volume
- **Up to 1 PiB** per resource
- CSI VolumeSnapshot support
- S3 remote backup
- Incremental backups

</div>

<div v-click class="mt-4 p-3 bg-yellow-500 bg-opacity-20 rounded-lg text-sm">

**World Record:** 14.8M IOPS hyper-converged

</div>

</div>

---
layout: image-right
image: https://images.unsplash.com/photo-1667264501379-c1537934c7ab?ixid=M3w4Mzc5NDJ8MHwxfGFsbHx8fHx8fHx8fDE3NjU4NjQ3OTl8&ixlib=rb-4.1.0&w=1920&h=1080&fit=crop&q=90
---

# Architecture Components

<div class="text-sm">

<v-clicks>

### LINSTOR Controller
- Single Deployment, REST API :3370, state in K8s

### LINSTOR Satellites
- DaemonSet, stateless, manages LVM/ZFS/DRBD

### CSI Driver
- Controller + Node pods, handles mount/unmount

### Piraeus Operator
- Single `LinstorCluster` CRD, automates everything

</v-clicks>

</div>

<!--
Photo by Kier in Sight Archives on Unsplash
-->

---

# Volume Provisioning Workflow

```mermaid {scale: 0.65}
sequenceDiagram
    participant Pod
    participant CSI
    participant LINSTOR
    participant Sat as Satellite
    participant DRBD

    Pod->>CSI: Create PVC
    CSI->>LINSTOR: REST API Call
    LINSTOR->>Sat: Create volume
    Sat->>DRBD: Configure & replicate
    DRBD-->>Pod: Mount & promote
```

---
layout: center
---

# Ideal Use Cases

<div class="grid grid-cols-2 gap-8 mt-8">

<div v-click class="p-6 bg-gradient-to-br from-blue-600 to-blue-800 rounded-xl">

### Databases

- PostgreSQL, MySQL, MongoDB
- **400,000+ IOPS** documented
- RAID-1 style = no striping overhead
- Transaction log performance

</div>

<div v-click class="p-6 bg-gradient-to-br from-green-600 to-green-800 rounded-xl">

### Message Queues

- Kafka, RabbitMQ
- Random write I/O patterns
- Real-time analytics
- Event processing

</div>

<div v-click class="p-6 bg-gradient-to-br from-purple-600 to-purple-800 rounded-xl">

### Edge Computing

- Small resource footprint
- Runs on single-board computers
- Central controller for edge sites
- Used by OpenNebula ONEedge

</div>

<div v-click class="p-6 bg-gradient-to-br from-orange-600 to-orange-800 rounded-xl">

### Hyperconverged Infrastructure

- Proxmox VE, OpenNebula, XCP-ng
- Topology-aware scheduling
- Prefers local data access
- Storage + compute co-located

</div>

</div>

---

# Real-World Deployments

<div class="grid grid-cols-3 gap-6 mt-8 text-center">

<div v-click class="p-4 bg-white bg-opacity-10 rounded-lg">
  <div class="text-3xl font-bold text-blue-400">600</div>
  <div class="text-sm">Nodes at WEDOS</div>
  <div class="text-xs opacity-50">K8s + OpenNebula + Proxmox</div>
</div>

<div v-click class="p-4 bg-white bg-opacity-10 rounded-lg">
  <div class="text-3xl font-bold text-green-400">911</div>
  <div class="text-sm">Emergency Dispatch</div>
  <div class="text-xs opacity-50">Critical Infrastructure</div>
</div>

<div v-click class="p-4 bg-white bg-opacity-10 rounded-lg">
  <div class="text-3xl font-bold text-purple-400">25+</div>
  <div class="text-sm">Years of DRBD</div>
  <div class="text-xs opacity-50">Battle-tested Technology</div>
</div>

</div>

<div v-click class="mt-6 text-sm">

### Industries: Finance (RTM Brazil, Payliance) • Telecom (WOW tel) • Research (Max Planck) • Automotive (Porsche Informatik) • Manufacturing (Hafele, SSI Schafer)

</div>

---
layout: two-cols
layoutClass: gap-4
---

# LINSTOR vs Rook-Ceph

<div class="text-xs">

| Capability | LINSTOR | Ceph |
|------------|---------|------|
| **Architecture** | RAID-1 replication | Distributed objects |
| **Block Storage** | Primary focus | Via RBD |
| **RWX/Object** | Limited | Native support |
| **CNCF** | Sandbox | Graduated |

</div>

<div class="grid grid-cols-2 gap-2 mt-2">
<div v-click class="p-2 bg-green-500 bg-opacity-20 rounded text-xs">

**LINSTOR:** 182% faster, 34% less CPU, simpler ops

</div>
<div v-click class="p-2 bg-blue-500 bg-opacity-20 rounded text-xs">

**Ceph:** Unified storage, large scale, RWX native

</div>
</div>

::right::

```mermaid {scale: 0.5}
graph TB
    subgraph LINSTOR
        A1[A] <-->|DRBD| A2[B]
        A1 <-->|DRBD| A3[C]
    end

    subgraph Ceph
        B1[OSD] --> C1[CRUSH]
        B2[OSD] --> C1
        C1 --> D1[PGs]
    end

    style A1 fill:#2ecc71
    style A2 fill:#2ecc71
    style A3 fill:#2ecc71
    style C1 fill:#e74c3c
```

---

# Resource Consumption Comparison

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### LINSTOR

```mermaid {scale: 0.55}
pie title Memory (MB)
    "Controller" : 512
    "Satellite" : 256
    "Tiebreaker" : 64
```

<div class="p-2 bg-green-500 bg-opacity-20 rounded text-xs">

3rd node can be a **Raspberry Pi** • Minimal CPU • Stateless

</div>

</div>

<div>

### Ceph

```mermaid {scale: 0.55}
pie title Memory (MB)
    "MON" : 4096
    "OSD" : 8192
    "MDS" : 4096
```

<div class="p-2 bg-red-500 bg-opacity-20 rounded text-xs">

4GB+ RAM per OSD • Dedicated CPUs • OSDs hit 8GB+

</div>

</div>

</div>

---
layout: image-right
image: https://images.unsplash.com/photo-1711409254907-fda1c4e05be0?ixid=M3w4Mzc5NDJ8MHwxfGFsbHx8fHx8fHx8fDE3NjU4NjQ4MDB8&ixlib=rb-4.1.0&w=1920&h=1080&fit=crop&q=90
---

# Decision Framework

<div class="text-sm">

## Choose LINSTOR When:

<v-clicks>

- Latency is critical (databases)
- Cluster size: 3-50 nodes
- Block storage is primary need
- Resource-constrained / simpler ops
- Data recoverable without special tools

</v-clicks>

</div>

<div v-click class="mt-4 p-3 bg-blue-500 bg-opacity-20 rounded text-sm">

**Choose Ceph When:** unified block+file+object • 10-1000+ nodes • RWX filesystems • latency not critical

</div>

<!--
Photo by Shawn Day on Unsplash
-->

---

# About LINBIT

<div class="grid grid-cols-2 gap-8">

<div>

### Company

<v-clicks>

- Founded **2001** in Vienna, Austria
- Creator: **Philipp Reisner** (DRBD inventor)
- ~65-70 employees
- US office in Tualatin, Oregon

</v-clicks>

<v-click>

### Business Model

- Open source core (GPL v2/v3)
- Enterprise subscriptions from **€40/TB/year**
- 24/7 support available
- GUI and certified packages

</v-click>

</div>

<div>

### Maturity Indicators

<v-clicks>

- **Linux kernel mainline since 2010**
  - Announced by Linus Torvalds
- **14.8 million IOPS** world record
- **140+ kernel versions** supported
- Active community at forums.linbit.com

</v-clicks>

<v-click>

<div class="mt-6 p-4 bg-gradient-to-r from-blue-600 to-purple-600 rounded-lg">

**CNCF Sandbox** since January 2021

Originally developed by DaoCloud + LINBIT

</div>

</v-click>

</div>

</div>

---
layout: center
class: text-center
background: https://images.unsplash.com/photo-1739054730201-4b6463484e3c?ixid=M3w4Mzc5NDJ8MHwxfGFsbHx8fHx8fHx8fDE3NjU4NjQ3OTh8&ixlib=rb-4.1.0&w=1920&h=1080&fit=crop&q=90
---

# Summary

<div class="grid grid-cols-3 gap-6 mt-12">

<div v-click class="p-6 bg-black bg-opacity-70 rounded-xl">
  <div class="text-4xl mb-4">🔧</div>
  <div class="font-bold">Proven Technology</div>
  <div class="text-sm opacity-75 mt-2">25+ years of DRBD, Linux kernel since 2010</div>
</div>

<div v-click class="p-6 bg-black bg-opacity-70 rounded-xl">
  <div class="text-4xl mb-4">⚡</div>
  <div class="font-bold">Database-Class Performance</div>
  <div class="text-sm opacity-75 mt-2">182% faster than Ceph, kernel-level speed</div>
</div>

<div v-click class="p-6 bg-black bg-opacity-70 rounded-xl">
  <div class="text-4xl mb-4">🛡️</div>
  <div class="font-bold">Simple & Recoverable</div>
  <div class="text-sm opacity-75 mt-2">Standard LVM/ZFS underneath, any admin can recover</div>
</div>

</div>

<div v-click class="mt-12 text-2xl">

**Mature technology with a CNCF Sandbox project wrapper**

</div>

<!--
Photo by Logan Voss on Unsplash
-->

---
layout: center
class: text-center
---

# Get Started

<div class="mt-8 grid grid-cols-2 gap-8">

<div class="p-6 bg-white bg-opacity-10 rounded-xl">

### Documentation

[piraeus.io](https://piraeus.io)

[linbit.com/drbd-user-guide](https://linbit.com/drbd-user-guide)

</div>

<div class="p-6 bg-white bg-opacity-10 rounded-xl">

### Community

[github.com/piraeusdatastore](https://github.com/piraeusdatastore)

[forums.linbit.com](https://forums.linbit.com)

</div>

</div>

<div class="mt-12">

```bash
# Quick Install with Piraeus Operator
kubectl apply -k "https://github.com/piraeusdatastore/piraeus-operator//config/default?ref=v2"
```

</div>

<div class="mt-8 text-sm opacity-50">

Images from Unsplash: imgix, Conny Schneider, Isaac Maffeis, Kier in Sight Archives, Shawn Day, Logan Voss

</div>
