# Changelog

## [v1.0.7] - 2026-12-08

### Fixed
- **Instant Post-Boot Navigation & View Transition Race Guard**:
  - Cleared the active view immediately with a loading skeleton on route switch (go()), preventing the Dashboard from lingering on screen while Files, Docker, or Virtualization chunks and cold boot APIs load.
  - Added navigation sequence guards (window.NAV_SEQ) across iewDashboard, iewFiles, iewDocker, iewLxc, and lazy chunk loading (__chunk) so slow in-flight requests from a previous view can no longer overwrite the active page or restart stale timers.
  - Cleared window._dockerPollTimer in clearViewTimers() to prevent background Docker polling leaks after leaving the Docker view.
  - Seeded DASH_PREFS from initial /settings on login to eliminate the redundant Dashboard /settings roundtrip and staggered post-login background prefetch/OTA checks to avoid saturating HTTP/1.1 browser connections on fresh boot.

## [v1.0.6] - 2026-11-14

### Added
- **Global Background File Transfer Manager & Floating Dock**:
  - Added a floating task manager dock anchored in the bottom-right corner for file uploads, copy, cut, and move operations.
  - File transfers run persistently in the background across folder changes and view navigation (Dashboard, Storage, Docker, Virtualization, Settings).
  - Compact floating pill mode showing aggregate transfer speed and completion percentage.
  - Topbar task counter button with animated spinner and badge showing active transfer count.
  - Tab unload protection (`beforeunload`) to prevent accidental data loss during active transfers.
  - Integrated completion and error tracking into the OS notification center.
- **HDD Standby & Spindown Idle Timer Management**:
  - Added native hard drive spindown configuration (`hdparm -S`) for mechanical rotational disks.
  - Real-time disk power state monitoring (`Active / Spinning` vs `Standby (Spun Down)`) in Storage management.
  - Dedicated timeout presets (10 min to 5 hours, or disabled) with instant sleep testing.
  - Persistent `cero-spindown.service` unit ensuring drive spindown settings survive system reboots.

### Improved & Fixed
- **VM Process Isolation & cgroup Decoupling**:
  - Decoupled QEMU VM lifecycles from the web daemon's systemd cgroup into independent transient scopes (`cero-vm-<name>.scope`).
  - Virtual machines now remain running without interruption when the Cero OS web service restarts or updates.
- **System Integrity Watchdog Stability**:
  - Refined `cero-integrity` monitoring to prevent false-positive service restarts during container and virtual machine initialization.
- **Real-Time Telemetry & SSE Responsiveness**:
  - Streamlined Server-Sent Events (SSE) for instant CPU, memory, network, and disk metrics across Dashboard and Settings views.
  - Lowered cache TTL and eliminated unnecessary DOM thrashing for smoother interface navigation.
- **Proxmox-Grade Container Telemetry**:
  - Implemented cgroup v2 delta CPU calculation, aligned memory accounting, and `statvfs` disk monitoring for LXC containers.
- **Upstream Docker Engine Upgrade**:
  - Upgraded appliance build configuration to use the latest official upstream Docker CE suite (`docker-ce`, `containerd.io`, `docker-compose-plugin`).

## [v1.0.5] - 2026-11-04

### Added
- **Docker Support Inside Containers (Docker-in-LXC)**:
  - Containers can now run Docker directly out of the box (Proxmox-compatible nesting) without permission errors or manual setup.
  - Automatically configured for all new containers and restored backups.
- **Container Backup & Restore**:
  - Full backup and restore for LXC containers using standard Proxmox-compatible archives (`vzdump`).
  - Safely keeps all files, user accounts, and permissions intact.
- **Accurate Resource Virtualization (LXCFS)**:
  - Containers now accurately report their assigned CPU cores and RAM limits (e.g. in aaPanel / htop) instead of showing the host's total hardware specs.

### Improved & Fixed
- **Virtual & Containers Sidebar Clarity**:
  - Fixed an issue where container items in the sidebar showed their IP address instead of their container name.
  - Container and VM names now display prominently, with full IP address details accessible via hover tooltip.
- **Automatic Network Setup & DHCP**:
  - Fixed an issue where fresh installations did not get an IP address automatically via DHCP on the network bridge (`br0`).
  - Host and bridge networks now connect immediately out of the box on both physical PCs and virtual machines.
- **Storage Drive Names & Layout**:
  - Internal storage drives now display their full names clearly without being cut off with dots (`...`).
  - Name shortening only applies to external USB drives with very long labels.
  - Aligned the USB icon neatly to the left side of the drive name in the sidebar.
- **Reliable Large File Uploads**:
  - Large file uploads in Files now transfer in smooth streams, preventing high memory usage and timeout errors.
- **Storage & VM Stability**:
  - Improved drive detection so offline drives do not cause scan errors.
  - Enforced complete network isolation when virtual machines are set to isolated/no-network mode.

## [v1.0.4] - 2026-11-01

### Added
- **Permanent Linux Software Bridge (`br0`)**:
  - Migrated host, guest VMs, and LXC containers to standard Linux software bridge (`br0`) architecture.
  - Automatic physical NIC enslavement with MAC address cloning, ensuring seamless router/switch compatibility without IP disruption.
  - Enabled full bidirectional L2 communication between guest VMs and Host NAS, allowing Windows/Linux VMs direct access to host SMB shares (`\\<nas-ip>`) and local services.
  - Dynamic `cero-bridge.service` boot initialization with automatic `dhcpcd` and `systemd-networkd` migration.
  - Bridge sysctl netfilter hardening (`net.bridge.bridge-nf-call-iptables = 0`) to prevent Docker firewall rules from dropping guest VM packets.
- **Virtual Machine noVNC Web Display & Controls**:
  - Integrated full-featured web console viewer powered by noVNC with automatic binary WebSocket subprotocol negotiation.
  - Added true 100vw/100vh modal expansion with responsive viewport canvas scaling and hotkey injection (Ctrl+Alt+Del, Windows Key).
  - Added support for UEFI OVMF firmware boot, Q35 machine type, and SATA bus configurations for modern Windows 10/11 guests.
- **External USB Storage Management**:
  - Automated detection and auto-mounting of removable USB drives to `/media`.
  - Added dedicated "External Drives" section in the Files sidebar with real-time capacity and safe ejection controls.
- **Defense-in-Depth OS Security Hardening**:
  - Sudoers privilege restriction for daemon execution, read-only system partition bind mounting, SHA-256 self-healing runtime integrity watchdog, and bytecode obfuscation.
- **Docker Network Resilience**:
  - Configured public upstream DNS fallbacks (`1.1.1.1`, `8.8.8.8`) in Docker daemon configuration to ensure uninterrupted image pulls.

### Fixed
- **VM Network Unicast Packet Dropping**: Enforced deterministic MAC address matching on virtual TAP interfaces to ensure gateway ARP responses reach the guest VM.
- **UI Reactivity on ISO Ejection**: Exported `lxcRefresh` to global window scope to eliminate toast reference errors and enable reactive media update.
- **USB Unmount & Auto-Remount Loop**: Resolved eject validation errors and prevented unwanted automatic remounting after explicit user ejection.

## [v1.0.3] - 2026-11-01

### Added
- **Realtime LXC Resource Telemetry**: Real-time background polling (2.5s interval) for container CPU, RAM, and Disk metrics with smooth CSS bar gliding and Proxmox-style color-coded thresholds (accent for normal, amber $\ge 75\text{--}80\%$, red $\ge 90\%$).
- **LXC Physical Disk Isolation**: Enforced loop virtual disk device backingstore (`rootdev`) with strict hardware quota limits, replacing directory-based storage to prevent host disk overconsumption.
- **LXC Lifecycle Activity Logging**: Integrated event logging in the container resource panel displaying timestamps, action badges, and status messages for container lifecycle events.
- **Dashboard Telemetry & Multi-Volume Aggregation**:
  - **DATA Widget**: Aggregated capacity and usage across all active data pools with explicit free space readouts (`X GB Free`).
  - **MEMORY Widget**: Added real-time available memory telemetry in widget header.
  - **CPU & Power**: Added live CPU power draw (W) and CPU package temperature streaming via SSE; prioritized `coretemp` / `k10temp` sensors over motherboard chipset sensors.
  - **Storage Sidebar**: Real-time telemetry status, capacity bars, and health indicators for sidebar volume mounts.
- **Linear-Style Floating Sidebar Toggle**: Redesigned sidebar collapse button into a floating border tab mathematically centered on the border crosshair (`translate(50%, 50%)`), unified across expanded and collapsed states.

### Fixed
- **Virtualization Navigation & Sidebar Isolation**: Fixed Files sidebar DOM elements and storage volume timers leaking into Virtualization view by scoping selectors to `#files_side`, adding route guards (`dataset.app === 'files'`), and clearing teardown timers.
- **SSE Feedback Loop & Screen Flickering**: Excluded sub-command `stats` from backend SSE container event broadcasts in `app.py` and converted container detail updates to in-place DOM manipulation in `chunk-lxc.js`, eliminating 2–3x screen flashing on container selection.
- **LXC Memory Calculation Accuracy**: Excluded `inactive_file` reclaimable page cache from cgroup memory statistics to reflect actual resident application usage rather than total cached memory.
- **LXC Console Modal & Fullscreen**: Expanded terminal modal dimensions, resolved text clipping via `ResizeObserver`, enabled true 100vw/100vh fullscreen mode with proper terminal dimension resize, and removed redundant modal footers.
- **Compact Viewport Layout**: Prevented container detail card squashing on compact/low-resolution screens (`flex: none`), enabled wrapping for long paths and IP addresses (`overflow-wrap: anywhere; word-break: break-word`), and added responsive toolbar button wrapping.
- **vCPU Label Grammar**: Corrected static pluralization to dynamically display `1 Core` vs `>1 Cores`.
- **Power Actions Authentication**: Added `credentials: "same-origin"` to shutdown and reboot API fetch calls to prevent HTTP 401 Unauthorized errors.
- **Branding & Visual Consistency**: Aligned CLI banner and system accent colors to high-contrast indigo (`#6366F1`) matching the web dashboard theme.

## [v1.0.2] - 2026-10-31

### Fixed
- **System & OTA Updates**: Prevent stale version shadowing after OTA upgrades. Backend (`app.py`), TUI console (`cero-console.sh`), and OTA helper now prioritize reading `build-info` directly from the active boot slot (`/boot/cero-{active}/build-info` or `/run/live/medium/cero-{active}/build-info`) and synchronize build metadata to the persistence overlay (`rw/etc/cero/build-info`), ensuring the displayed version updates reliably.
- **Persistent Cloud Mounts**: Transitioned transient `systemd-run` rclone instances to dedicated persistent systemd unit services (`/etc/systemd/system/rclone-{name}.service`) with `Type=notify`, `Restart=always`, and `RestartSec=10` to survive reboots and process exits.
- **Auto-Heal Cloud Storage**: Added self-healing recovery to the storage list endpoint to automatically detect and restart stale or unmounted rclone units on demand.
- **FUSE Permissions**: Enabled `user_allow_other` in `/etc/fuse.conf` across installation scripts and ISO builds, ensuring `/media/{name}` mounts are accessible to unprivileged services.
- **File Manager Resilience**: Added automatic directory retry handling and background storage status polling in the Web UI to prevent empty directory listings.

## [v1.0.1a] - 2026-10-30

### Fixed
- **OTA Update & Boot**: Bundle kernel (`vmlinuz`) and `initrd.img` into OTA packages and add automatic kernel replication to standby partition to fix `/cero-b/vmlinuz not found` boot error.
- **OTA Verification**: Require real package assets before triggering update availability and remove simulation mock payload.

## [v1.0.1] - 2026-10-30

### Fixed
- **Cloud Storage**: Include `rclone` and `fuse3` in base system and ISO installer image to fix Google Drive mount.
