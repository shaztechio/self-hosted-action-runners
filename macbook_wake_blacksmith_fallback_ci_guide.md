# On-Demand Clamshell MacBook Pro macOS CI Runner (with Apple TV Sleep Proxy & Cloud Fallback)

This guide shows how to use your **M3 MacBook Pro** in clamshell mode as an on-demand **macOS / Xcode GitHub Actions runner**—woken automatically over your LAN by your always-on **TerraMaster F4-424 Pro** Linux runner via an **Apple TV / HomePod Bonjour Sleep Proxy**—with automatic cloud fallback to either **Blacksmith (`blacksmith.sh`)** or **GitHub's built-in `macos-latest` runners** whenever the MacBook is unplugged, away from home, or busy.

---

## Architecture Overview

```mermaid
flowchart TD
    A["Push / PR in GitHub Org"] --> B["TerraMaster NAS Runner: select-runner"]
    B --> C["SSH wake poke + caffeinate via Apple TV Sleep Proxy"]
    C --> D{"Poll GitHub Org Runners API (up to 30s)"}
    D -->|"macbook-m3 online & idle"| E["build-mac on M3 MacBook Pro"]
    D -->|"Offline / unreachable / busy"| F["build-mac on Blacksmith M4 or GitHub macos-latest"]
```

- **Why this works cleanly:** Your TerraMaster NAS is already online 24/7. The tiny `select-runner` pre-flight job runs there in seconds (0 cloud minutes), wakes the MacBook if it's docked at home, and routes `build-mac` dynamically using GitHub Actions' `fromJson(needs.select-runner.outputs.runner)`.

---

## Phase 1: Verify Your Apple TV / HomePod Sleep Proxy

1. Ensure your **Apple TV** (or **HomePod / HomePod mini**), **M3 MacBook Pro**, and **TerraMaster NAS** are on the **same subnet / VLAN**. *(Bonjour mDNS sleep-proxy handoffs do not cross isolated VLANs unless mDNS reflection and wake-packet forwarding are configured.)*
2. On your MacBook Pro, open Terminal and run (press `Ctrl+C` after 2–3 seconds):
   ```bash
   dns-sd -B _sleep-proxy._udp
   ```
3. Confirm your Apple TV or HomePod appears in the list.
   - **If nothing appears:** Check that the Apple TV is on the same Wi-Fi/LAN and not in a separate guest/IoT VLAN. If you don't have an Apple TV/HomePod on the same LAN, skip sleep on AC power using **Option B** in Phase 2 (`sudo pmset -c sleep 0`) or connect a cheap USB-C Ethernet adapter.

---

## Phase 2: Configure the M3 MacBook Pro

### 1. Enable Remote Login (SSH)
Open **System Settings → General → Sharing → Remote Login** and toggle it **On**. Allow access for your macOS user (or **Only these users** → add your macOS account).

> [!NOTE]
> Enabling Remote Login causes macOS to register TCP port 22 with your Apple TV Sleep Proxy before going to sleep, so incoming SSH attempts trigger Wake-on-Demand.

### 2. Assign a Static LAN IP (DHCP Reservation)
In your router's DHCP settings, reserve a fixed IP address for your MacBook Pro's Wi-Fi (or Ethernet) MAC address—for example, `192.168.1.50`.
- **Why IP instead of `macbook.local`?** Docker containers (like the `myoung34/github-runner` container on your TerraMaster NAS) normally use bridge networking without an Avahi/mDNS daemon, so `.local` names often fail to resolve inside CI steps unless you use the MacBook's static LAN IP.

### 3. Configure Power Management (`pmset` on AC Power Only)
Use `-c` (charger/AC power) so battery behavior (`-b`) stays completely normal when you travel:

- **Option A — Sleep on AC, Wake via Sleep Proxy (recommended):**
  ```bash
  sudo pmset -c womp 1 tcpkeepalive 1 powernap 1 standby 0 autopoweroff 0
  ```
  *Why:* `standby 0 autopoweroff 0` stops macOS from dropping into deep hibernation while plugged in, keeping Wi-Fi wakeable overnight via the Apple TV Sleep Proxy.

- **Option B — Never Sleep While Plugged In (zero-wake fallback):**
  ```bash
  sudo pmset -c sleep 0 displaysleep 5 disksleep 0
  ```
  *Why:* No Sleep Proxy or SSH wake needed—whenever the MacBook is on AC power at your desk, it stays online; the instant you unplug it to leave, it sleeps normally and CI routes to Blacksmith.

### 4. Protect the Battery (50–60% Charge Cap)
Keeping a MacBook plugged in 24/7 at 100% degrades battery health. Install **AlDente** or the open-source CLI **`batt`** and cap maximum charge at **50–60%** so macOS runs straight off AC power while docked.

- *(Optional)* Plug in a **~S\$5 HDMI dummy plug** if your Xcode UI tests need an active virtual display in clamshell mode.

### 5. Create a Restricted Wake-Only SSH Key
On your MacBook (or NAS), generate a dedicated Ed25519 key used **solely** to wake the MacBook and hold it awake for 5 minutes:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/macbook_wake_ed25519 -N "" -C "gh-actions-wake"
```

Add the **public** key (`~/.ssh/macbook_wake_ed25519.pub`) to `~/.ssh/authorized_keys` on the MacBook, prefixed with strict command restrictions so that even if the key were misused, it can **only** execute `caffeinate` and cannot open an interactive shell or forward ports:

```text
command="/usr/bin/caffeinate -i -t 300",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-ed25519 AAAA... gh-actions-wake
```

Ensure strict permissions on the MacBook:
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Copy the **private** key (`~/.ssh/macbook_wake_ed25519`) to save as a GitHub Secret in Phase 4, then test it locally:
```bash
ssh -i ~/.ssh/macbook_wake_ed25519 YOUR_MAC_USER@192.168.1.50
```
It should hang silently for 300 seconds (or exit cleanly once `Ctrl+C`'d) while holding `caffeinate` active.

---

## Phase 3: Register the macOS Runner Service on the MacBook Pro

1. In your **GitHub Organization**, go to **Settings → Actions → Runner groups** and confirm your **`private-nas-runners`** group is restricted to **Private repositories only** (never public repos).
2. Go to **Organization → Settings → Actions → Runners → New self-hosted runner** → select **macOS** + **ARM64**.
3. On your MacBook Pro, download and extract the runner into `~/actions-runner`, then register it **once** at the Organization level:
   ```bash
   mkdir -p ~/actions-runner && cd ~/actions-runner
   # Paste GitHub's curl + tar commands here

   ./config.sh \
     --url https://github.com/YOUR_ORG_NAME \
     --token YOUR_ORG_TOKEN \
     --name macbook-m3 \
     --runnergroup private-nas-runners \
     --labels macbook-m3
   ```
4. Install and start it as a **LaunchAgent** so it connects automatically on login/wake and has access to your login Keychain (important for Xcode code signing & Simulator tests):
   ```bash
   ./svc.sh install
   ./svc.sh start
   ./svc.sh status
   ```
5. Verify in **Organization → Settings → Actions → Runners** that `macbook-m3` shows **Idle** (green).

> [!TIP]
> If you keep FileVault enabled and reboot the MacBook, macOS stops at the pre-boot unlock screen until you log in once. Also keep Auto-Login or a LaunchAgent session active if builds require Keychain code-signing certificates.

---

## Phase 4: Choose Your Cloud Fallback & Set Up GitHub Secrets

### 1. Choose Between Blacksmith (`blacksmith.sh`) and GitHub Built-In Runners

| Option | `runs-on` Label | Free Tier (Private Repos) | Overage / Paid Rate | Requirements & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Option A: Blacksmith (`blacksmith.sh`)** | `blacksmith-6vcpu-macos-latest` | **150 free macOS mins/mo** *(3,000 x64 2vCPU mins/mo ÷ 20×)* | ~US\$0.08/min *(40% off with `;scheduling=flex`)* | Requires a **GitHub Organization** + installing the Blacksmith GitHub App. Faster M4 hardware + local SSDs. |
| **Option B: GitHub Built-In Hosted Runners** | `macos-latest` *(or `macos-15`)* | **200 free macOS mins/mo** on GitHub Free *(2,000 Linux mins/mo ÷ 10×; unlimited on public repos)* | ~US\$0.08/min | **Zero extra setup**—works on both Organizations and personal accounts out of the box. |

- **To use Option A (Blacksmith):**
  1. Sign in to [blacksmith.sh](https://blacksmith.sh) and install the **Blacksmith GitHub App** on your **GitHub Organization**.
  2. Set an Organization/Repo **Variable** (optional) `FALLBACK_RUNNER` = `blacksmith-6vcpu-macos-latest` *(or `blacksmith-6vcpu-macos-latest;scheduling=flex` for non-urgent builds at 40% off)*.
- **To use Option B (GitHub Built-In Runners):**
  1. No app or external account needed—GitHub's `macos-latest` works immediately.
  2. Leave `FALLBACK_RUNNER` unset (the workflow below defaults to `macos-latest`) or explicitly set `FALLBACK_RUNNER` = `macos-latest`.
  - *(Personal account note: if you are not using a GitHub Organization, poll `https://api.github.com/repos/${GITHUB_REPOSITORY}/actions/runners` with a repo PAT that has **Administration: Read** instead of the `/orgs/...` endpoint.)*

### 2. Add Organization / Repository Secrets & Variables
In **GitHub Organization → Settings → Secrets and variables → Actions**, create these secrets (scoped to your private repos):

| Type / Name | Value |
| :--- | :--- |
| **Secret:** `ORG_RUNNERS_READ_TOKEN` | Fine-grained PAT with **Organization permissions → Self-hosted runners: Read-only** *(used by `select-runner` to check if `macbook-m3` is online and idle)* |
| **Secret:** `MACBOOK_WAKE_SSH_KEY` | Contents of `~/.ssh/macbook_wake_ed25519` (private key) |
| **Secret:** `MACBOOK_USER` | Your macOS short username (e.g., `shazron`) |
| **Secret:** `MACBOOK_LAN_IP` | Your MacBook's reserved static IP (e.g., `192.168.1.50`) |
| **Variable (optional):** `FALLBACK_RUNNER` | `macos-latest` *(default if omitted)* or `blacksmith-6vcpu-macos-latest` |

> [!CAUTION]
> **Private repositories only:** Never run self-hosted NAS or MacBook runners on public repositories, and restrict the `ORG_RUNNERS_READ_TOKEN` and `MACBOOK_WAKE_SSH_KEY` secrets to trusted private repos.

---

## Phase 5: Complete GitHub Actions Workflow

Copy [`workflows/mac-ci.yml`](workflows/mac-ci.yml) to `.github/workflows/mac-ci.yml` in any private repository in your Organization (and replace `YOUR_ORG_NAME` with your GitHub Organization name). It wakes the MacBook via your TerraMaster NAS Linux runner, checks if `macbook-m3` is online & idle, and falls back to `vars.FALLBACK_RUNNER` (`macos-latest` by default, or `blacksmith-6vcpu-macos-latest` if configured) when unreachable or busy.

---

## Phase 6: Verification & Troubleshooting

### Three Tests to Run After Setup
1. **Docked & awake:** Trigger the workflow via `workflow_dispatch` (`auto`). `select-runner` should pick `["self-hosted","macOS","ARM64","macbook-m3"]` on attempt 1 (~5s).
2. **Docked & sleeping (clamshell):** Put the MacBook to sleep (`Apple menu → Sleep` or close the lid on AC), wait 2 minutes, and trigger again. The Apple TV Sleep Proxy should wake the MacBook via the SSH poke and `macbook-m3` should pick up `build-mac` within 10–25 seconds.
3. **Away from home / unplugged:** Unplug the MacBook or turn off its Wi-Fi and trigger again. After 30 seconds, `select-runner` cleanly falls back to your configured `FALLBACK_RUNNER` (`macos-latest` or `blacksmith-6vcpu-macos-latest`) with zero failed jobs.

### Common Gotchas

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| MacBook wakes briefly then goes right back to sleep before job starts | macOS "Dark Wake" times out in ~30s | Confirm `~/.ssh/authorized_keys` triggers `/usr/bin/caffeinate -i -t 300`, or switch to `sudo pmset -c sleep 0` |
| `select-runner` falls back even when MacBook is asleep at home | Sleep Proxy missing or different VLAN; or `standby 1` kicked in overnight | Verify `dns-sd -B _sleep-proxy._udp` shows Apple TV/HomePod on the same subnet, and ensure `sudo pmset -c standby 0 autopoweroff 0` |
| SSH hangs or fails with `Name or service not known` | Used `.local` hostname inside Docker container | Use the static LAN IP (`MACBOOK_LAN_IP`) instead of `.local` |
| MacBook is online but `select-runner` falls back to Blacksmith | `macbook-m3` is currently `busy` running another job | Expected behavior (`busy == false` check prevents queueing behind a long local build); remove `and .busy == false` in `jq` if you prefer queueing |
| `codesign` fails on `macbook-m3` after wake | macOS Keychain locked after reboot/sleep | Unlock the login keychain at the start of CI or disable keychain auto-lock (`security set-keychain-settings ~/Library/Keychains/login.keychain-db`) |
