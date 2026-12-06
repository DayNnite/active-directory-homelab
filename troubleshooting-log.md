# Troubleshooting Log: Active Directory Homelab

A record of the problems I hit while building `DC01` / `corp.lab.local`, written the way I'd document a helpdesk ticket: **symptom → investigation → root cause → resolution → prevention**.

| # | Issue | Phase | Severity | Status |
|---|---|---|---|---|
| 1 | VM booted to UEFI `Shell>` prompt | VM boot | Low | Resolved |
| 2 | Server Core installed instead of Desktop Experience | OS install | Medium | Resolved (reinstall) |
| 3 | Risk of Windows Setup boot loop | OS install | Low | Prevented |
| 4 | DNS delegation warning during DC promotion | AD DS config | Informational | Expected, no action |

---

## Issue 1: VM Booted to the UEFI `Shell>` Prompt

**Environment:** UTM on macOS, Windows Server 2025 ISO attached as a virtual CD/DVD

**Symptom**
On first power-on, the VM showed a UEFI interactive shell (`Shell>`) instead of the Windows Setup screen.

**Investigation**
- Confirmed the ISO was attached to the VM in UTM.
- Remembered that Windows install media shows a short *"Press any key to boot from CD or DVD..."* prompt, which times out after a few seconds.

**Root Cause**
I missed the boot-from-CD prompt. With no key press, the UEFI firmware skipped the ISO, found no OS on the empty disk, and dropped to the UEFI shell.

**Resolution**
1. Typed `exit` at the `Shell>` prompt to return to the firmware menu.
2. Opened the **Boot Manager**.
3. Picked the CD/DVD device that held the Windows Server ISO.
4. Pressed a key right away when *"Press any key to boot from CD or DVD"* appeared.
5. Windows Setup loaded normally.

**Prevention / Takeaway**
Watch the console from power-on and be ready to press a key. The UEFI Boot Manager is the standard way to pick a boot device by hand, on VMs and physical machines.

---

## Issue 2: Installed Server Core Instead of Desktop Experience

**Symptom**
After installation, the server booted to a command prompt with the **SConfig** text menu and no Server Manager or desktop.

**Investigation**
- Checked the edition list in Windows Setup again.
- Windows Server lists each edition twice: a plain entry (for example *Windows Server 2025 Datacenter*), which is **Server Core**, and an entry ending in **(Desktop Experience)**, which includes the GUI.

**Root Cause**
I chose the plain **Datacenter** image, which installs Server Core.

**Resolution**
1. Booted back into Windows Setup from the ISO.
2. Chose **Custom: Install Windows only (advanced)**.
3. **Deleted the existing partitions** on the 60 GB virtual disk so the install started clean.
4. Selected **Windows Server 2025 Datacenter (Desktop Experience)** and finished the installation.

**Prevention / Takeaway**
- Read the full edition name before clicking Next.
- On current Windows Server versions you can't convert Server Core to Desktop Experience in place, so this needs a reinstall.
- Server Core is still useful: it has a smaller attack surface and fewer updates, and it's managed remotely with PowerShell, RSAT, or Windows Admin Center. I plan to practice it later.

---

## Issue 3: Preventing a Windows Setup Boot Loop

**Symptom / Risk**
Windows Setup restarts the machine after copying files. If the installation ISO is still mounted and first in the boot path, the VM can boot back into Setup instead of finishing the install from disk.

**Root Cause**
Installation media left attached after it was no longer needed.

**Resolution**
After the file-copy phase finished, I **ejected the ISO** from the VM's CD/DVD drive in UTM, then let the VM restart. It booted from the virtual disk and finished setup (device configuration and the Administrator password).

**Prevention / Takeaway**
Remove or disconnect installation media (ISOs, USB drives) once setup no longer needs them. This is standard practice when imaging workstations and servers.

---

## Issue 4 (Informational): DNS Delegation Warning During DC Promotion

**Symptom**
The **DNS Options** page of the AD DS Configuration Wizard showed:

> A delegation for this DNS server cannot be created because the authoritative parent zone cannot be found or it does not run Windows DNS server.

![DNS delegation warning](images/04-dns-delegation-warning.png)

**Analysis**
- `corp.lab.local` is a **new root domain in a new forest**.
- Delegation means the *parent* zone (here, `lab.local` or `local`) points to this DNS server. No parent zone exists in this lab, so there's nothing to delegate from.
- The message itself says that unless you're integrating with existing DNS infrastructure, *"no action is required."*

**Resolution**
Left **Create DNS delegation** unchecked and continued. Promotion succeeded.

**Takeaway**
Not every yellow warning is a problem. Read the whole message, understand why it appears, and decide whether it applies to your setup.

---

[← Back to README](README.md)
