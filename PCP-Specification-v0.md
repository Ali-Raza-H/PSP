**PCP**

Portable Compute Protocol

Technical Specification — Version 0.1 Draft

Author: Ali Raza  |  Status: Draft  |  Target Platform: Linux (Arch)


# **1. Project Overview**
PCP (Portable Compute Protocol) is an open protocol that allows a user to carry their complete personal computing environment on a standard USB storage device and execute it entirely on any host machine by borrowing the host's hardware resources — CPU, RAM, and GPU. When the USB device is removed, the protocol guarantees that no trace of the session remains on the host machine.

PCP solves three problems simultaneously that no existing solution addresses together:

- Speed — the OS runs entirely in host RAM, not from the USB device, eliminating the USB bandwidth bottleneck entirely.
- Portability — the user's full environment, files, and configuration travel on a pocket-sized device and work on any compatible host.
- Zero residue — when the device is removed, every byte of session data is cryptographically and physically erased from the host.

## **1.1 Primary Use Cases**
Version 1 targets three equally weighted use cases:

- Personal — a user's complete personalised Linux environment available on any machine they sit at.
- Privacy-focused — a user operating on an untrusted machine leaves no forensic evidence of their session.
- Enterprise — an employee working from a personal or shared machine with zero corporate data residue on the host.

## **1.2 Version 1 Scope**

|**Parameter**|**V1 Decision**|**Rationale**|
| :- | :- | :- |
|Host OS support|Linux (Arch-based hosts)|Simplest path to working proof of concept. Windows and macOS support deferred to v2.|
|Guest OS|Arch Linux + Hyprland|Minimal, fast boot, Wayland-native, fully customisable.|
|Device hardware|Standard USB drive (32GB)|Maximum accessibility. No custom hardware required for v1.|
|GPU support|Passthrough if host supports it, software fallback otherwise|Best effort — protocol attempts VFIO passthrough, falls back to virtio-gpu.|
|Session persistence|User chooses per session|Stateless (wipe all) or stateful (encrypt and save back to USB).|
|Authentication|Password at boot|Simple and reliable for v1. TPM-sealed keys deferred to v2.|
|OS image filesystem|ext4 (read-only mount)|Standard, well-understood, easy to build and debug.|


# **2. System Architecture**
PCP has two sides: the device side (what lives on the USB) and the host side (what runs on the machine the USB is plugged into). These two sides communicate through a defined sequence of events from plug-in to teardown.

## **2.1 Storage Layout on the USB Device**
The USB device is partitioned into exactly two partitions:

|**Partition**|**Label**|**Filesystem**|**Size**|**Contents**|**Access**|
| :- | :- | :- | :- | :- | :- |
|p1|PCP\_OS|ext4 (read-only)|~4GB|Compressed OS image, capability manifest, boot configuration|Read-only at all times. Never written to during a session.|
|p2|PCP\_DATA|ext4 inside LUKS encryption|Remaining space (~28GB)|User home directory, personal files, SSH keys, application config|Mounted read-write during session. Encrypted at rest. Key destroyed on unplug.|

## **2.2 Capability Manifest**
The root of the PCP\_OS partition contains a file named pcp-manifest.json. This file is read by the host daemon on plug-in and declares the resource requirements of the OS image. The host daemon uses this file to decide whether the host has sufficient resources and to configure the VM accordingly.

The manifest file must contain exactly the following fields:

{ "protocol": "PCP/0.1",

`  `"os\_image": "pcp-arch-hyprland.img",

`  `"os\_hash\_sha256": "<sha256 of the OS image file>",

`  `"min\_ram\_mb": 4096,

`  `"request\_ram\_mb": 8192,

`  `"min\_cpu\_cores": 2,

`  `"request\_cpu\_cores": 4,

`  `"gpu\_passthrough": true,

`  `"session\_mode": "prompt"

}

The session\_mode field controls teardown behaviour. Accepted values are: stateless (always wipe, never save), stateful (always save session to USB), and prompt (ask the user at eject time). V1 uses prompt as the default.

## **2.3 Full Session Workflow**
The complete lifecycle of a PCP session from plug-in to clean teardown:

1. User inserts USB device into host machine.
1. udev rule on host detects the device by its partition label PCP\_OS.
1. Host daemon (pcp-daemon) is triggered by udev. It reads pcp-manifest.json.
1. Daemon checks host has sufficient free RAM, CPU cores, and optionally IOMMU support for GPU passthrough.
1. If host resources are insufficient, daemon displays an error notification and exits cleanly. Nothing is mounted.
1. If resources are sufficient, daemon copies the OS image from USB into a RAM-backed tmpfs. This takes approximately 3-8 seconds for a 2-4GB image over USB 3.0.
1. Once the copy is complete, the USB's OS partition is unmounted. The USB is no longer needed for OS execution.
1. Daemon launches a QEMU/KVM virtual machine using the RAM-resident OS image as the root filesystem.
1. VM is configured with: allocated RAM, allocated CPU cores, GPU passthrough or virtio-gpu fallback, and the USB's encrypted data partition (PCP\_DATA) passed through as a virtual block device.
1. VM boots. LUKS prompt appears asking for the user's password to unlock PCP\_DATA.
1. User enters password. PCP\_DATA is decrypted and mounted as /home inside the VM.
1. Hyprland compositor starts. User's desktop environment is ready.
1. User works normally. All processes, temp files, and cache live in VM RAM. All personal file saves go to the encrypted PCP\_DATA partition on the USB.
1. User triggers eject: either by pressing a physical button on the USB device, running the pcp-eject command inside the VM, or physically removing the USB.
1. If eject is graceful: session mode prompt appears. User chooses stateless (wipe) or stateful (save then wipe).
1. If stateful: VM memory is encrypted with a session key and written to PCP\_DATA before teardown.
1. Teardown sequence executes in order (see Section 5 for full detail).
1. Host resumes normal operation. No trace of the session remains.


# **3. Component Inventory**
PCP consists of exactly six software components. Each component has a single, clearly defined responsibility. No component performs tasks outside its defined scope.

|**Component**|**Language**|**Runs on**|**Responsibility**|
| :- | :- | :- | :- |
|pcp-daemon|Rust|Host machine (userspace)|Orchestrates the entire session lifecycle. Reacts to udev plug/unplug events. Reads manifest. Launches and terminates the VM. Triggers teardown.|
|pcp-initramfs|Bash|USB device (early boot)|Custom initramfs hook that copies the OS image from USB into host RAM before the VM boots. Handles the toram copy sequence.|
|pcp-teardown|Rust + C (FFI)|Host machine (userspace + kernel)|Executes the wipe sequence on session end. Zeroes VM RAM pages, flushes GPU VRAM, issues CPU cache invalidation, destroys LUKS key material.|
|pcp-gpu-flush|C|Host machine (userspace)|Vendor-specific GPU VRAM zeroing. Detects GPU vendor (NVIDIA/AMD/Intel) and calls the appropriate API to zero all VRAM pages allocated to the VM.|
|pcp-notify|Bash/Python|Host machine (userspace)|Displays desktop notifications on the host during key events: device detected, VM ready, eject requested, teardown complete. Uses libnotify.|
|pcp-setup|Bash|USB device (setup time)|One-time script run when initialising a new USB device. Partitions the drive, creates the LUKS container, builds and writes the OS image, generates the manifest.|


# **4. Component Specifications**
## **4.1 pcp-daemon**
pcp-daemon is a persistent background service running on the host machine. It is the central coordinator of the entire protocol. It starts automatically with the host OS via a systemd service unit.

### **Trigger: device plug-in**
pcp-daemon is woken by a udev rule that fires when a block device with partition label PCP\_OS appears. The udev rule is:

ACTION=="add", SUBSYSTEM=="block",

ENV{ID\_FS\_LABEL}=="PCP\_OS",

RUN+="/usr/local/bin/pcp-daemon start %k"

### **Plug-in sequence (pcp-daemon start)**
1. Read /dev/%k to identify the device node.
1. Mount PCP\_OS partition read-only at /tmp/pcp-mount-XXXX (temp directory, random suffix).
1. Read and parse pcp-manifest.json. Validate all required fields are present. If validation fails: send error notification via pcp-notify, unmount, exit.
1. Check host free RAM >= manifest.min\_ram\_mb. If not: notify user 'Insufficient RAM', unmount, exit.
1. Check host free CPU cores >= manifest.min\_cpu\_cores. If not: notify user 'Insufficient CPU', unmount, exit.
1. If manifest.gpu\_passthrough is true: check IOMMU is enabled by reading /sys/kernel/iommu\_groups/. If IOMMU not available: log warning, set gpu\_mode = virtio.
1. Create RAM tmpfs at /tmp/pcp-ram-XXXX with size = manifest.request\_ram\_mb + 512MB overhead.
1. Copy OS image file from mount point into RAM tmpfs using dd. Verify sha256 of copied image matches manifest.os\_hash\_sha256. If mismatch: notify 'Image integrity failure', wipe tmpfs, unmount, exit.
1. Unmount PCP\_OS partition. USB OS partition is now idle.
1. Identify PCP\_DATA partition (same device, second partition). Do not mount it on the host. Pass it directly to QEMU as a raw block device.
1. Launch QEMU/KVM VM with parameters defined in Section 4.1.1.
1. Send notification: 'PCP session active'.
1. Enter monitoring loop: watch for udev remove event on the device node.

### **4.1.1 QEMU launch parameters**
pcp-daemon launches the VM with the following QEMU arguments. These are not negotiable — they enforce the isolation and resource constraints of the protocol.

qemu-system-x86\_64 \

`  `-enable-kvm \

`  `-m <request\_ram\_mb>M \

`  `-smp <request\_cpu\_cores> \

`  `-drive file=/tmp/pcp-ram-XXXX/pcp-arch-hyprland.img,format=raw,if=virtio \

`  `-drive file=/dev/<PCP\_DATA\_partition>,format=raw,if=virtio \

`  `-display gtk,gl=on \

`  `-vga none \

`  `-device virtio-gpu-gl \          # replaced with VFIO line if GPU passthrough

`  `-net nic,model=virtio \

`  `-net user \

`  `-no-reboot \

`  `-daemonize \

`  `-pidfile /tmp/pcp-qemu.pid

If GPU passthrough is enabled, replace the virtio-gpu-gl lines with:

`  `-device vfio-pci,host=<pci\_address\_of\_gpu> \

`  `-vga none

The host PCI address of the GPU is discovered by pcp-daemon by reading /sys/bus/pci/devices/ and matching the GPU device class (0x030000 or 0x030200). The daemon must verify the GPU IOMMU group contains only the GPU and its audio function before attempting passthrough.

### **Trigger: device removal**
udev fires the remove event when the USB device is physically disconnected or the user runs pcp-eject inside the VM. The udev rule is:

ACTION=="remove", SUBSYSTEM=="block",

ENV{ID\_FS\_LABEL}=="PCP\_OS",

RUN+="/usr/local/bin/pcp-daemon teardown %k"

On remove, pcp-daemon immediately calls pcp-teardown. It does not wait. It does not attempt to save state unless stateful mode was pre-selected before removal (since on a hard pull there is no time for a prompt).

### **Failure handling**
If the QEMU process exits unexpectedly (crash), pcp-daemon detects this via the pidfile becoming stale, immediately runs pcp-teardown without user prompt, and sends a notification: 'PCP session ended unexpectedly. Host wiped.'

## **4.2 pcp-initramfs**
pcp-initramfs is a custom mkinitcpio hook installed on the USB's OS image. Its job is to execute the toram copy before the OS mounts its root filesystem. This is what allows the OS to run entirely from host RAM with the USB idle after boot.

The hook file lives at /etc/initcpio/hooks/pcp-toram on the OS image. Its logic:

1. Identify the USB device by looking for a partition labelled PCP\_OS.
1. Mount PCP\_OS read-only.
1. Create a tmpfs in RAM sized to fit the OS image with 20% headroom.
1. Copy the entire root filesystem from the USB partition into the tmpfs using cp -a.
1. Unmount PCP\_OS.
1. Switch root to the tmpfs. From this point the OS runs entirely from RAM.

The hook is added to HOOKS in /etc/mkinitcpio.conf on the OS image before the filesystem hook. mkinitcpio is run to rebuild the initramfs with this hook included.

## **4.3 pcp-teardown**
pcp-teardown is the most critical component in the protocol. It is responsible for the zero-residue guarantee. It must be called by pcp-daemon on every session end, whether graceful or hard pull. It executes the following steps in strict order and must not skip any step regardless of errors in previous steps.

### **Step 1: Final sync (graceful eject only)**
If the eject was graceful (not a hard pull), send SIGTERM to the QEMU process. Wait up to 10 seconds for the guest OS to flush disk buffers and shut down cleanly. If the guest does not shut down within 10 seconds, send SIGKILL and proceed immediately.

### **Step 2: GPU VRAM flush**
Call pcp-gpu-flush (Section 4.4). This must complete before VM memory is freed because the GPU may hold references to VM memory that need to be released first. pcp-teardown waits for pcp-gpu-flush to return before proceeding.

### **Step 3: VM RAM zeroing**
After QEMU exits (either cleanly or via SIGKILL), pcp-teardown locates the VM's memory backing. QEMU allocates VM RAM as a large anonymous mmap region. pcp-teardown finds this region by reading /proc/<qemu\_pid>/maps before the process exits, extracts the start address and size of the anonymous region, then calls memset on that region with 0x00.

If the QEMU process has already exited before pcp-teardown can read its maps, the RAM tmpfs at /tmp/pcp-ram-XXXX is instead zeroed by writing /dev/zero over its contents, then the tmpfs is unmounted and the mount point deleted.

### **Step 4: CPU cache invalidation**
After zeroing RAM, pcp-teardown writes a zeroed buffer of size equal to the host L3 cache (read from /sys/devices/system/cpu/cpu0/cache/index3/size) to force eviction of all VM data from CPU caches. This is a userspace approximation — it floods the cache with zeros, displacing any remaining VM data through normal cache eviction. This is sufficient for the v1 threat model.

### **Step 5: LUKS key destruction**
pcp-teardown calls cryptsetup erase on the PCP\_DATA partition. This overwrites the LUKS header and all key slots with random data. The encryption key is permanently destroyed. All data on PCP\_DATA becomes unrecoverable ciphertext. The user must re-initialise PCP\_DATA with pcp-setup to use it again — this is intentional and by design.

IMPORTANT: LUKS erase destroys the ability to decrypt user data permanently. This is only called in stateless mode. In stateful mode, the session state is written back to PCP\_DATA before this step, and only the in-memory key material is destroyed, not the LUKS header.

### **Step 6: Cleanup**
Delete all temporary directories: /tmp/pcp-ram-XXXX, /tmp/pcp-mount-XXXX, /tmp/pcp-qemu.pid. Send notification via pcp-notify: 'PCP session ended. Host clean.'

## **4.4 pcp-gpu-flush**
pcp-gpu-flush is a standalone C program that zeroes all VRAM pages allocated to the PCP VM. It must handle three GPU vendors: NVIDIA, AMD, and Intel. It detects the vendor at runtime and calls the appropriate API.

### **NVIDIA**
Use the NVML (NVIDIA Management Library) C API. The logic is: initialise NVML, get the device handle for the GPU used by the VM, allocate a buffer equal to total VRAM size, write zeros to it (forcing all VRAM pages to be written), free the buffer, shutdown NVML.

nvmlInit();

nvmlDeviceGetHandleByIndex(0, &device);

nvmlDeviceGetMemoryInfo(device, &memInfo);

// allocate full VRAM, zero-fill, free

nvmlShutdown();

### **AMD**
Use the ROCm SMI library (rocm\_smi\_lib). Equivalent pattern to NVML: initialise, get device, allocate full VRAM buffer, zero-fill, free, shutdown.

### **Intel**
Use the Intel Level Zero API (ze\_api.h). Same pattern.

### **Fallback**
If no vendor library is detected or the GPU is virtio (software rendering), pcp-gpu-flush exits immediately with success code 0. There is no VRAM to flush for virtio-gpu.

## **4.5 pcp-notify**
pcp-notify is a minimal Bash or Python script that sends desktop notifications to the host user using notify-send (libnotify). It takes two arguments: a title string and a body string. It is called by pcp-daemon and pcp-teardown at key lifecycle events.

Events and their notification messages:

- Device detected: title='PCP Device Detected' body='Reading manifest and checking resources...'
- VM ready: title='PCP Session Active' body='Your environment is running. Eject safely with pcp-eject.'
- Eject requested: title='PCP Ejecting' body='Saving session...' or 'Wiping session...' depending on mode.
- Teardown complete: title='PCP Session Ended' body='Host is clean. Safe to remove device.'
- Error: title='PCP Error' body=<specific error message>

## **4.6 pcp-setup**
pcp-setup is a one-time Bash script run by the user on their own Linux machine when they want to initialise a new USB device for PCP use. It must be run as root. It takes one argument: the device node of the USB drive (e.g. /dev/sdb).

pcp-setup performs the following steps in order:

1. Warn the user that all data on the device will be destroyed. Require explicit confirmation.
1. Wipe the partition table: wipefs -a /dev/sdX
1. Create a new GPT partition table: parted /dev/sdX mklabel gpt
1. Create partition 1 (PCP\_OS): 4GB, ext4, labelled PCP\_OS.
1. Create partition 2 (PCP\_DATA): remaining space, labelled PCP\_DATA\_PLAIN initially.
1. Format PCP\_OS as ext4: mkfs.ext4 -L PCP\_OS /dev/sdX1
1. Set up LUKS encryption on PCP\_DATA: cryptsetup luksFormat /dev/sdX2. User is prompted for their password at this step.
1. Open the LUKS container: cryptsetup open /dev/sdX2 pcp-data
1. Format the opened container as ext4: mkfs.ext4 -L PCP\_DATA /dev/mapper/pcp-data
1. Close the LUKS container: cryptsetup close pcp-data
1. Build the Arch Linux OS image (see Section 6 for full image build specification).
1. Write the OS image to PCP\_OS partition: dd if=pcp-arch-hyprland.img of=/dev/sdX1 bs=4M
1. Generate pcp-manifest.json with correct sha256 hash of the written image.
1. Write pcp-manifest.json to the root of PCP\_OS partition.
1. Sync and unmount: sync, umount /dev/sdX1
1. Print completion message: 'PCP device ready. Insert into any compatible host to begin.'


# **5. Teardown Decision Matrix**
The teardown behaviour varies depending on how the session ended and what session mode the user chose. pcp-daemon must handle all four cases.

|**Eject type**|**Session mode**|**Save state?**|**LUKS erase?**|**RAM zeroed?**|**GPU flushed?**|
| :- | :- | :- | :- | :- | :- |
|Graceful (pcp-eject cmd)|Stateless|No|Yes — full LUKS header erase|Yes|Yes|
|Graceful (pcp-eject cmd)|Stateful|Yes — encrypted, written to PCP\_DATA|No — key material zeroed in memory only|Yes|Yes|
|Hard pull (cable removed)|Any|No — no time|Yes — immediate LUKS erase|Yes|Yes|
|VM crash|Any|No|Yes — immediate LUKS erase|Yes|Yes|

In all four cases, RAM is zeroed and GPU VRAM is flushed. These steps are unconditional. The only variation is whether state is saved and whether the LUKS header is destroyed.


# **6. OS Image Build Specification**
The OS image is an Arch Linux installation with Hyprland as the desktop environment. It is built once by pcp-setup and written to the PCP\_OS partition. It must be reproducible — given the same build script, two runs should produce byte-for-byte identical images (modulo timestamps).

## **6.1 Base system packages**
The following packages are installed and no others, unless listed in Section 6.3. Keeping the image minimal reduces RAM copy time at boot.

- base, base-devel, linux, linux-firmware
- networkmanager — for network connectivity inside the VM
- hyprland — Wayland compositor
- waybar — status bar
- kitty — terminal emulator
- wofi — application launcher
- dunst — notification daemon
- pipewire, pipewire-pulse, wireplumber — audio
- xdg-user-dirs — standard home directory structure
- polkit — privilege management
- cryptsetup — for LUKS operations inside the VM
- util-linux — for mount, lsblk, etc.
- mkinitcpio — for rebuilding initramfs with pcp-toram hook

## **6.2 PCP-specific configuration inside the image**
The following changes are made to the base Arch install before the image is captured:

1. pcp-initramfs hook is copied to /etc/initcpio/hooks/pcp-toram and /etc/initcpio/install/pcp-toram.
1. pcp-toram is added to HOOKS array in /etc/mkinitcpio.conf, placed before the filesystems hook.
1. mkinitcpio -P is run to rebuild initramfs with the new hook.
1. A systemd service unit for auto-mounting PCP\_DATA on boot is installed at /etc/systemd/system/pcp-data-mount.service.
1. The pcp-eject command is installed at /usr/local/bin/pcp-eject. It sends a signal to pcp-daemon on the host via a virtio serial channel to initiate graceful teardown.
1. Hyprland config is set to a minimal working state: terminal keybind, launcher keybind, wallpaper.
1. A first-boot script runs on initial session start to prompt the user to configure their environment.

## **6.3 What is deliberately excluded**
The following are explicitly not included in v1 to keep the image small and the scope manageable:

- Web browser — user installs their preferred browser on first boot into PCP\_DATA
- Office applications
- Development tools — user installs as needed
- Flatpak or Snap runtimes
- Any proprietary software


# **7. Inter-Component Communication**
The components communicate through three mechanisms. These are the only permitted communication channels. No component may communicate with another component through any other mechanism.

|**From**|**To**|**Mechanism**|**Purpose**|
| :- | :- | :- | :- |
|udev|pcp-daemon|udev RUN rule executes pcp-daemon binary|Trigger session start and teardown on device plug/unplug|
|pcp-daemon|pcp-teardown|Direct process spawn (execv)|Trigger teardown sequence|
|pcp-daemon|pcp-gpu-flush|Direct process spawn (execv)|Trigger GPU VRAM wipe|
|pcp-daemon|pcp-notify|Direct process spawn (execv) with args|Send desktop notifications to host user|
|pcp-eject (inside VM)|pcp-daemon (on host)|virtio serial device /dev/vport0p1 inside VM, read by pcp-daemon on host|Signal graceful eject intent from inside the VM|
|pcp-teardown|pcp-gpu-flush|Direct process spawn (execv), waits for exit code 0|GPU flush must complete before RAM zeroing|


# **8. Security Considerations**
## **8.1 What v1 protects against**
- Session data surviving on host RAM after unplug — mitigated by explicit RAM zeroing.
- Session data surviving in host swap — mitigated by disabling swap in the guest and using zram for any memory pressure.
- User files readable by host OS during session — mitigated by LUKS encryption. Host sees ciphertext only.
- OS image tampering — mitigated by sha256 verification of the image before boot.
- GPU VRAM data surviving — mitigated by pcp-gpu-flush on teardown.

## **8.2 What v1 does NOT protect against (deferred to v2)**
- A malicious host reading VM RAM during the session — requires AMD SEV-SNP or Intel TDX memory encryption, not available on all consumer hardware.
- A malicious host with a compromised hypervisor — requires TPM-based attestation.
- Thunderbolt DMA attacks before the session starts — requires host IOMMU to be pre-configured and enforced at firmware level.
- Cold boot attacks on host RAM — mitigated partially by immediate zeroing, but not fully without memory encryption.

## **8.3 Password handling**
The LUKS password is entered by the user inside the VM at boot. It never transits the host in plaintext. The LUKS key derived from the password exists only inside the VM's memory space. The host daemon never handles, stores, or sees the LUKS password or derived key at any point.


# **9. Testing and Verification**
Each component must be verified independently before end-to-end testing. The following tests must pass before v1 is considered functional.

## **9.1 Component tests**

|**Component**|**Test**|**Pass condition**|
| :- | :- | :- |
|pcp-setup|Run pcp-setup on a 32GB USB. Inspect partition layout.|Two partitions exist. PCP\_OS is ext4, PCP\_DATA is LUKS-encrypted ext4. Manifest exists on PCP\_OS with valid sha256.|
|pcp-daemon (plug-in)|Insert PCP device into host. Observe system logs.|QEMU process starts. VM boots. Hyprland appears.|
|pcp-initramfs|Inside the VM, unmount the USB OS partition manually.|VM continues running. No errors. All processes still functional.|
|pcp-eject|Run pcp-eject inside VM. Observe teardown.|VM terminates. All teardown steps complete. Notifications appear.|
|pcp-teardown (RAM)|After teardown, use /proc/kcore or a memory analysis tool to scan for known strings from the session.|No session data found in host RAM.|
|pcp-teardown (LUKS)|After stateless teardown, attempt to mount PCP\_DATA with the original password.|Mount fails. cryptsetup reports invalid LUKS header.|
|pcp-gpu-flush|After teardown, use GPU vendor tools to inspect VRAM contents.|VRAM reads as zeros or random garbage. No session framebuffer data visible.|
|Hard pull test|Physically remove USB during active session. Inspect host.|Teardown completes automatically. RAM clear. LUKS erased. No orphaned QEMU process.|


# **10. Implementation Notes for the Coding Agent**
This section contains specific guidance for the AI coding agent implementing this specification. Read this section before writing any code.

## **10.1 Language and build system**
- pcp-daemon: Rust. Use tokio for async. Use the nix crate for low-level Linux syscalls. Use serde\_json for manifest parsing. Build with cargo.
- pcp-teardown: Rust with unsafe blocks for the memset operations. Use std::fs to locate QEMU maps before process exit. Call pcp-gpu-flush via std::process::Command.
- pcp-gpu-flush: C. Compile with gcc. Link against nvml (NVIDIA), rocm\_smi (AMD), or ze\_loader (Intel) depending on detected GPU. Use dlopen to load vendor libraries dynamically so the binary works on machines without any specific vendor library installed.
- pcp-setup: Bash. Must run as root. Use set -e so any failed command aborts the script immediately.
- pcp-initramfs: Bash. Must be compatible with the mkinitcpio hook API. Follow mkinitcpio hook conventions exactly.
- pcp-notify: Python 3 using subprocess to call notify-send. Falls back to printing to stdout if notify-send is not available.

## **10.2 Error handling philosophy**
Every error in pcp-daemon and pcp-teardown must follow this rule: on any error, always proceed to the next teardown step. Never abort teardown early due to an error in a previous step. A failed GPU flush does not prevent RAM zeroing. A failed RAM zero does not prevent LUKS erase. The teardown sequence must always run to completion. Errors are logged to /var/log/pcp-daemon.log but do not halt the sequence.

## **10.3 File paths — do not deviate**

|**File**|**Path**|
| :- | :- |
|pcp-daemon binary|/usr/local/bin/pcp-daemon|
|pcp-teardown binary|/usr/local/bin/pcp-teardown|
|pcp-gpu-flush binary|/usr/local/bin/pcp-gpu-flush|
|pcp-notify script|/usr/local/bin/pcp-notify|
|pcp-setup script|/usr/local/bin/pcp-setup|
|pcp-eject script (on USB image)|/usr/local/bin/pcp-eject|
|udev rules file|/etc/udev/rules.d/99-pcp.rules|
|systemd service unit|/etc/systemd/system/pcp-daemon.service|
|Daemon log file|/var/log/pcp-daemon.log|
|RAM tmpfs mount base|/tmp/pcp-ram-<random>|
|OS mount base|/tmp/pcp-mount-<random>|
|QEMU PID file|/tmp/pcp-qemu.pid|
|Manifest filename on USB|pcp-manifest.json|
|OS image filename on USB|pcp-arch-hyprland.img|

## **10.4 Build and install order**
Components must be built and installed in this order on the host machine:

1. Build and install pcp-gpu-flush (C, compiled first as it has no dependencies on other PCP components).
1. Build and install pcp-teardown (Rust, depends on pcp-gpu-flush being present at the path above).
1. Build and install pcp-notify (Python, no build step required).
1. Build and install pcp-daemon (Rust, depends on pcp-teardown and pcp-notify being present).
1. Install udev rules file and reload: udevadm control --reload-rules
1. Install and enable systemd service: systemctl enable --now pcp-daemon.service
1. Install pcp-setup script.

pcp-initramfs and pcp-eject are installed inside the OS image by pcp-setup, not on the host.


# **11. Out of Scope for V1**
The following are explicitly deferred to future versions. The coding agent must not implement these in v1 even if they seem straightforward.

- Windows or macOS host support.
- TPM-based attestation — verifying the device identity cryptographically.
- AMD SEV-SNP or Intel TDX memory encryption.
- Multiple simultaneous PCP sessions on one host.
- Network filesystem support (the VM uses the host's NIC via NAT only).
- Biometric authentication.
- OTA updates to the OS image on the USB.
- GUI configuration tool for pcp-daemon.
- Custom PCB hardware. V1 uses a standard USB drive only.


*End of PCP Specification v0.1*

*This document is the authoritative reference for all implementation work.*
PCP Specification v0.1 — Confidential Draft
