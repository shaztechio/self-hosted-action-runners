# TerraMaster F4-424 Pro (TOS 7): Windows & Linux GitHub Actions Runner Guide

This guide covers setting up your **TerraMaster F4-424 Pro** (Intel Core i3-N305 8-core `x86_64`, 32 GB DDR5, TOS 7) as a headless self-hosted GitHub Actions runner for **`windows-x64`** (via TOS 7's native KVM **VMs** app) and **`linux-x64`** (via **Docker Manager**), leaving your Mac dedicated solely to macOS / Xcode builds.

---

## 1. Hardware Prep (SSD & Networking)

### Installing a New SSD
- **M.2 2280 NVMe SSD (strongly recommended for VMs):**
  - M.2 slots are **not hot-swappable** and require sliding off the side cover to access the two internal M.2 slots.
  - **Procedure:** Shut down cleanly via TOS 7 → wait for fans/LEDs to power off → **unplug the power cord** → slide off the side cover → install the M.2 SSD and secure it → reassemble, plug in, and power on.
  - Initialize the new NVMe drive as a **Btrfs** storage space in TOS 7 (do not host the Windows VM disk on spinning HDDs; Windows Update and compiler/git I/O will bottleneck severely).
- **2.5" SATA SSD in an empty front bay:** Front bays are hot-swappable, though a clean shutdown still takes two minutes and carries zero risk.

### Dual 2.5GbE Cabling Strategy
You do **not** need a second network cable—one 2.5GbE port easily handles NAS file traffic plus CI runner git/package transfers. However, connecting **Port 2** to your switch is useful if you dedicate it exclusively to VMs:

| Setup | Recommended? | Notes |
| :--- | :--- | :--- |
| **Single cable on Port 1** | Yes (simplest) | Run TOS 7 management, Docker, and OVS/VMs on Port 1. |
| **Dedicated Port 2 for OVS / VMs** | **Best if using 2 cables** | Keep Port 1 for TOS 7 / SMB management and enable **OVS only on Port 2**. Prevents OVS changes from locking you out of TOS 7, and on a managed switch lets you place Port 2 on an **isolated CI VLAN** (internet access only, blocked from your LAN and NAS shares). |
| **Link Aggregation (LACP)** | Usually unnecessary | Requires a managed switch supporting 802.3ad; a single transfer still caps at 2.5 Gbps. |

> [!TIP]
> On an unmanaged switch with two cables on the same subnet, do **not** assign a second default gateway on Port 2—keep Port 1 as the primary gateway for TOS 7 and use Port 2 solely as the OVS bridge for VMs.

---

## 2. TOS 7 Prerequisites

1. **Remove VirtualBox (if installed):** TOS 7 replaced VirtualBox with the native KVM-based **VMs** app, and the two **cannot coexist**. If you upgraded from TOS 6, uninstall VirtualBox in **App Center** first.
2. **Verify Btrfs Storage:** Confirm your target NVMe storage space uses the **Btrfs** file system (TOS 7 `VMs` requires Btrfs).
3. **Enable Open vSwitch (OVS):**
   - Go to **Control Panel** → **Network Service** → **Interface**.
   - Select your target wired interface (Port 1, or Port 2 if dedicated), click **OVS**, and **Enable** it.
4. **Install the `VMs` App:** Open **App Center**, search for **`VMs`**, and install it.
5. **Prepare and Upload Two ISOs to a NAS Shared Folder:**
   - **Windows Installer ISO:** **Windows Server 2022 / 2025 x64** (cleanest for CI) or **Windows 11 Pro x64**.
   - **VirtIO Guest Drivers ISO (`virtio-win.iso`):** Download the latest stable ISO from the Fedora VirtIO project (`https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`). Windows needs these drivers to recognize the KVM virtual disk and network adapter.

---

## 3. Create the Windows VM in TOS 7 `VMs`

1. Open **VMs** → **Virtual Machine** tab → click **`+`** (top left).
2. Configure the VM parameters:
   - **OS Type:** `Windows`
   - **Storage Space:** Select your **Btrfs NVMe** volume
   - **CPU:** **4–6 vCPUs** *(reserves 2–4 cores for TOS 7, SMB, and Docker)*
   - **RAM:** **8–12 GB** *(out of 32 GB DDR5)*
   - **Firmware:** **`UEFI`** *(cannot be changed after VM creation)*
   - **Virtual Disk:** **120–150 GB** on the Btrfs NVMe volume, bus type **`VirtIO`**
   - **Network:** Attach to your **OVS** interface with adapter model **`VirtIO`**
   - **CD/DVD 1:** Your **Windows ISO**
   - **CD/DVD 2:** **`virtio-win.iso`**
3. Open the new VM's **Settings** and set **Auto start** to **Enabled** so the runner boots automatically whenever the NAS reboots.
4. Select the VM → **Power On** → open the **Web Console (VNC)**.

---

## 4. Install Windows, VirtIO Drivers & a Local Account

### A. Bypass TPM / Secure Boot (Windows 11 Only, If Prompted)
If Windows 11 setup reports *"This PC can't run Windows 11"*:
1. Press `Shift + F10` to open Command Prompt and run `regedit`.
2. Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\Setup`, create a subkey named **`LabConfig`**, and add two `DWORD (32-bit)` values set to **`1`**:
   - `BypassTPMCheck` = `1`
   - `BypassSecureBootCheck` = `1`
3. Close Registry Editor and Command Prompt, click Back, and continue.

### B. Load the VirtIO Storage Driver
1. At the Windows drive-selection screen, no disk will be listed initially.
2. Click **Load driver** → Browse to the `virtio-win` CD drive → select **`viostor\w11\amd64`** *(or `w10\amd64` / `2k22\amd64` / `vioscsi\...` matching your OS and bus type)*.
3. Select the **Red Hat VirtIO SCSI controller** driver. Your NVMe-backed virtual disk will appear; proceed with installation.

### C. Create a Local Offline Account (Current Methods)

> [!IMPORTANT]
> Microsoft removed the old `oobe\bypassnro.cmd` script (and `start ms-cxh:localonly`) in newer Windows 11 builds (25H2/26H2). Use one of the reliable methods below instead.

- **Option 1 — Windows Server 2022 / 2025 (Recommended for CI):** Never asks for a Microsoft Account, omits consumer bloat/OneDrive, and closely matches GitHub's `windows-2022` / `windows-2025` images.
- **Option 2 — Windows 11 Pro ("Domain join instead"):**
  1. Connect the network (load `NetKVM` from `virtio-win.iso` if needed, or load it when prompted).
  2. Choose **Set up for work or school** → click **Sign-in options** → select **Domain join instead**.
  3. Create a local admin account (e.g., `runner`). *(Pro/Enterprise only; unavailable on Home editions.)*
- **Option 3 — Unattended Answer File (`autounattend.xml`, most future-proof):**
  - Use [`windows/autounattend.xml`](windows/autounattend.xml) (see packaging instructions in the [Appendix](#appendix-ready-to-use-autounattendxml) below). It auto-loads VirtIO drivers, bypasses TPM/Secure Boot/NRO, creates a local `runner` admin account, enables RDP, disables sleep, excludes `C:\actions-runner` from Defender, and installs `virtio-win-guest-tools.exe`.
- **Option 4 — Manual Registry Fallback (Windows 11 builds where only `.cmd` was removed):**
  - Press `Shift + F10` during OOBE and run:
    ```cmd
    reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE /v BypassNRO /t REG_DWORD /d 1 /f
    shutdown /r /t 0
    ```
  - After reboot, choose **"I don't have internet"** and create your local account.

### D. Install Guest Tools & Tune for Headless CI
1. On the Windows desktop, open the `virtio-win` CD drive and run **`virtio-win-guest-tools.exe`**. This installs the VirtIO NIC driver (enabling internet), QEMU guest agent, balloon memory driver, and display driver. Reboot when finished.
2. **Enable Remote Desktop (RDP):** **Settings** → **System** → **Remote Desktop** → **On** *(much smoother than VNC for maintenance)*.
3. **Disable Sleep:** **Settings** → **System** → **Power** → set Screen & Sleep to **Never**.
4. **Add Defender Exclusion:** **Windows Security** → **Virus & threat protection** → **Manage settings** → **Exclusions** → add folder **`C:\actions-runner`** to prevent real-time scanning from slowing down builds.

---

## 5. Install Toolchains & Register the Windows Runner Service

1. Open **PowerShell as Administrator** inside the Windows VM and install base build tools (adjust to your projects):
   ```powershell
   winget install -e --id Git.Git
   winget install -e --id Microsoft.VisualStudio.2022.BuildTools
   # Optional: Node.js, Python, Rust, .NET SDK, CMake, etc.
   ```
   *(If you compile C/C++ with MSVC, open **Visual Studio Installer** afterward and add the **Desktop development with C++** workload.)*

2. **Register once at the GitHub Organization level (recommended):**
   - First, ensure your **`private-nas-runners`** runner group exists under **Organization → Settings → Actions → Runner groups** (restricted to **Selected** or **Private repositories only**).
   - Go to **Organization → Settings → Actions → Runners → New self-hosted runner** → select **Windows** + **x64**.
   - *(Note: GitHub only offers Repository, Organization, and Enterprise scopes—there is no personal-account-wide scope. If your repos are under a personal user account rather than an Org, you must register per repository instead.)*

3. In **Administrator PowerShell**, create `C:\actions-runner`, run the download/extract commands shown on GitHub, and configure it as a **Windows Service**:
   ```powershell
   mkdir C:\actions-runner
   cd C:\actions-runner
   # Paste GitHub's Invoke-WebRequest and Expand-Archive commands here

   # Option A (Recommended): Register ONCE for your entire GitHub Organization
   .\config.cmd --url https://github.com/YOUR_ORG_NAME --token YOUR_ORG_TOKEN --runnergroup private-nas-runners --labels nas

   # Option B (Personal user account only — must be repeated per repository):
   # .\config.cmd --url https://github.com/YOUR_USER/YOUR_REPO --token YOUR_REPO_TOKEN --labels nas
   ```
   When prompted:
   - **Runner name:** press Enter or give it a name like `terramaster-windows`
   - **Run runner as service? `[Y/N]`:** `Y`
   - **Service account:** Enter your local `.\runner` account and password (rather than `NETWORK SERVICE`) if your builds depend on user-installed SDKs, `winget` user paths, or code-signing certificates.

4. Confirm the service is running:
   ```powershell
   Get-Service actions.runner.*
   ```
   Check GitHub **Settings → Actions → Runners**—status should show **Idle** (green).

5. **Take a Clean Btrfs Snapshot:**
   - Shut down the Windows VM cleanly once toolchains and the runner service are verified.
   - In TOS 7, take a **Btrfs snapshot** of the volume/folder containing the VM disk, then power the VM back on. You can roll back to this clean baseline anytime a Windows Update or build misconfigures the environment.

6. **Reference it in `.github/workflows/*.yml`:**
   ```yaml
   jobs:
     build-windows:
       runs-on: [self-hosted, Windows, X64, nas]
   ```

---

## 6. Bonus: Add a Native `linux-x64` Organization-Wide Runner via TOS 7 Docker Manager

Rather than running a second Linux VM, you can run a lightweight native `linux-x64` GitHub Actions runner shared across your **GitHub Organization** in **TOS 7 Docker Manager** → **Project** (Docker Compose).

### Step A: Configure Your GitHub Organization First
1. **Create a restricted Runner Group (critical for NAS security):**
   - Go to **GitHub Organization → Settings → Actions → Runner groups → New runner group**.
   - Name it **`private-nas-runners`**.
   - Under **Repository access**, select **Selected repositories** (private only) or **Private repositories**—never allow public repositories.
2. **Choose an authentication method:**
   - **Option A — GitHub App (recommended, no expiring PAT):** Create an Org-owned GitHub App with **Organization permissions → Self-hosted runners: Read & Write**, install it on your Organization, and download its `.pem` private key.
   - **Option B — Fine-grained PAT (simpler setup):** Generate a PAT owned by your Organization/admin user with **Organization permissions → Self-hosted runners: Read & Write**.

### Step B: Deploy `compose.yml` in TOS 7 Docker Manager

Use [`docker/compose.yml`](docker/compose.yml) as the Docker Compose project configuration in **TOS 7 Docker Manager → Project**, filling in `YOUR_ORG_NAME` and either Option A (`APP_ID`, `APP_LOGIN`, `APP_PRIVATE_KEY`) or Option B (`ACCESS_TOKEN`).

### Why These Settings Matter on TOS 7
- **`EPHEMERAL: "true"`:** The runner executes one job, deregisters, and exits; Docker's `restart: unless-stopped` immediately spins up a clean runner so jobs from different repos never leak workspace files or environment state.
- **`UNSET_CONFIG_VARS: "true"`:** Strips `APP_PRIVATE_KEY` / `ACCESS_TOKEN` from the runner process environment after registration so workflow steps cannot read them via `env`.
- **Matching `/tmp/gh-runner-work:/tmp/gh-runner-work`:** Required when mounting `/var/run/docker.sock`—if workflows run Docker containers or `uses:` container actions, the host Docker daemon resolves workspace volume paths identically inside and outside the runner container.
- **`cpus: 2.0` / `mem_limit: 4g`:** Prevents Linux CI builds from starving TOS 7 or your Windows KVM VM.
- **Scaling to 2 concurrent runners:** Remove `container_name: gh-runner-linux` and deploy with `docker compose up -d --scale github-runner=2` (`RUNNER_NAME_PREFIX` will auto-suffix unique names).

Target it in any Organization repo workflow:
```yaml
jobs:
  build-linux:
    runs-on: [self-hosted, linux, x64, nas]
```

---

## 7. Security & Hybrid Burst Reminders

> [!CAUTION]
> **Private repositories only:** Never attach a self-hosted runner on your NAS to a **public repository**. Anyone opening a pull request on a public repo can trigger workflows that execute arbitrary code inside your VM or Docker container on your home network.

- **Isolate NAS data:** Do **not** mount your personal SMB shares into the Windows VM or Linux runner container. If possible, place Port 2 (OVS) on a separate VLAN with internet-only firewall rules.
- **Hybrid cloud burst (optional):** The i3-N305 uses 8 efficiency cores—great for Node, Python, Go, .NET, and moderate builds, though heavy C++ compiles will be slower than bare-metal cloud runners. You can keep the NAS runner for unlimited private/nightly builds and optionally use **Blacksmith (`blacksmith.sh`)** free tier (~1,500 2vCPU Windows minutes/month for GitHub Organizations) for urgent PR checks.

---

## Appendix: Ready-to-Use `autounattend.xml`

The unattended answer file is located at [`windows/autounattend.xml`](windows/autounattend.xml).

> [!WARNING]
> Replace both occurrences of `CHANGE_ME_STRONG_PASSWORD` before building your ISO. If installing **Windows Server 2022/2025** instead of Windows 11, update `w11` in `<DriverPaths>` to `2k22` or `2k25`.

### Packaging into an ISO for TOS 7 `VMs` (Optical Drive Slots)
**"Optical drives"** simply means the **virtual CD/DVD-ROM slots** where you attach `.iso` files to your VM. A fully unattended KVM Windows install needs to feed Windows Setup **3 items** at boot: (1) the Windows Installer ISO, (2) `virtio-win.iso`, and (3) `autounattend.xml` (wrapped in an ISO, since Windows Setup automatically reads `autounattend.xml` from the **root** of any mounted CD/DVD drive).

- **How to check how many slots TOS 7 `VMs` allows:** In the VM creation wizard (or the VM's **Settings** before booting), look at the **CD/DVD / ISO** section. If there is an **Add / `+`** button allowing a 3rd CD/DVD drive, you can mount all 3 ISOs separately. If there are only **2 fixed ISO fields** (*Boot/OS ISO* + *Additional/Driver ISO*), you are limited to 2.
- **Recommended shortcut (skip checking — works with 2 or more slots):** Bundle `autounattend.xml` into the root of `virtio-win.iso` to create one combined `virtio-win-unattend.iso`, so you only ever mount **ISO 1 (`Windows 11.iso`)** and **ISO 2 (`virtio-win-unattend.iso`)**:
  ```bash
  mkdir -p ~/Desktop/virtio-unattend
  # Mount virtio-win.iso in Finder, copy all contents into ~/Desktop/virtio-unattend,
  # copy your edited windows/autounattend.xml to ~/Desktop/virtio-unattend/autounattend.xml, then:
  hdiutil makehybrid -iso -joliet -o ~/Desktop/virtio-win-unattend.iso ~/Desktop/virtio-unattend
  ```
- **Optional (only if TOS 7 `VMs` allows a 3rd optical drive):** Build a standalone ISO containing only `autounattend.xml`:
  ```bash
  mkdir -p ~/Desktop/unattend-iso
  cp windows/autounattend.xml ~/Desktop/unattend-iso/
  hdiutil makehybrid -iso -joliet -o ~/Desktop/autounattend.iso ~/Desktop/unattend-iso
  ```
- Disk partitioning and edition selection are intentionally left interactive so this file cannot accidentally wipe the wrong volume.
