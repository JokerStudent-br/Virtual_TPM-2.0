# Virtual_TPM-2.0

Virtual_TPM-2.0 is a cross-platform manager for software TPM 2.0 instances and virtual-machine TPM devices. It provides a Tkinter graphical interface and a headless command-line interface that share the same core engine.

> **Security boundary:** A software TPM is not a firmware TPM and does not install a physical TPM 2.0 device in the host. It can provide a TPM 2.0 endpoint to compatible applications and virtual machines. It does not automatically provide Windows host TPM Base Services (TBS), Windows Hello, BitLocker hardware protection, Secure Boot attestation, or firmware-backed key storage.

## 1. Features

- Graphical desktop interface (default launch) with Dashboard, Profiles, Profile Editor, TPM Configuration, Compatibility, Virtual Machines, Security, Diagnostics, Logs, Startup, and About.
- English default language with language selection for Portuguese, Spanish, German, French, and Chinese. Navigation is translated; some detailed page text may remain English.
- Independent profile state directories and exclusive state locks.
- Linux software TPM backend based on `swtpm` and local Unix sockets.
- Windows Hyper-V virtual TPM management through Microsoft's Hyper-V PowerShell cmdlets.
- Optional Windows `swtpm.exe` adapter for local clients that support the selected endpoint/TCTI. This is not a Windows TBS provider.
- QEMU discovery and TPM emulator argument generation.
- Libvirt domain inventory and persistent TPM 2.0 device attach/detach through `virsh`.
- Headless CLI and long-running service entry point.
- JSON configuration, diagnostics, backups, and local-only defaults.

## 2. Requirements

### Common
- Python 3.10 or newer.
- Tkinter for the graphical interface.
- PyInstaller only when building standalone executables.

### Debian / Ubuntu
- `python3`, `python3-venv`, `python3-tk`.
- `swtpm` and `swtpm-tools` for software TPM execution.
- Optional: `tpm2-tools`, `qemu-system-x86`, `libvirt-clients`, `libvirt-daemon-system`.

### Fedora
- `python3`, `python3-tkinter`.
- `swtpm` and `swtpm-tools`.
- Optional: `tpm2-tools`, `qemu-kvm`, `libvirt-client`, `libvirt-daemon-kvm`.

### Windows
- Python 3.10+ with Tcl/Tk.
- Hyper-V and its PowerShell module for Hyper-V vTPM operations.
- Optional trusted Windows-compatible `swtpm.exe` for the software endpoint adapter.
- Hyper-V management changes require appropriate administrative privileges.

## 3. Installation

### Debian / Ubuntu

From the extracted `Virtual_TPM-2.0` project directory:

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-tk swtpm swtpm-tools tpm2-tools
# Optional virtual-machine integration:
sudo apt install -y qemu-system-x86 libvirt-clients libvirt-daemon-system
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

### Fedora

```bash
sudo dnf install -y python3 python3-tkinter swtpm swtpm-tools tpm2-tools
# Optional virtual-machine integration:
sudo dnf install -y qemu-kvm libvirt-client libvirt-daemon-kvm
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

### Windows

Open PowerShell in the extracted project directory:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
py -3 -m pip install --upgrade pip
py -3 -m pip install -e .
```

If PowerShell blocks local activation scripts, either use an approved execution-policy setting for the current user or invoke `.venv\Scripts\python.exe` directly. Do not disable system-wide security policy merely to install this application.

## 4. Launching the application

### Graphical mode (default)

```bash
python Virtual_TPM-2.0.py
```

On Windows:

```powershell
py -3 Virtual_TPM-2.0.py
```

The legacy `OpenTPM-Start.py` launcher remains in the source tree for compatibility. The new `Virtual_TPM-2.0.py` launcher opens the graphical application directly.

## 5. Headless operation

The headless CLI does not import Tkinter:

```bash
python Virtual_TPM-2.0-Headless.py status
python Virtual_TPM-2.0-Headless.py diagnostics
python Virtual_TPM-2.0-Headless.py profiles list
python Virtual_TPM-2.0-Headless.py profiles create --id lab --name "Lab TPM"
python Virtual_TPM-2.0-Headless.py engine start --profile default --backend auto
python Virtual_TPM-2.0-Headless.py engine status --profile default
python Virtual_TPM-2.0-Headless.py engine stop --profile default
python Virtual_TPM-2.0-Headless.py vms list
python Virtual_TPM-2.0-Headless.py vms attach-tpm my-domain --version 2.0
python Virtual_TPM-2.0-Headless.py vms detach-tpm my-domain
```

Windows Hyper-V commands (when the Hyper-V module is installed):

```powershell
py -3 Virtual_TPM-2.0-Headless.py vms hyperv-list
py -3 Virtual_TPM-2.0-Headless.py vms hyperv-enable-tpm "Windows 11 Dev"
py -3 Virtual_TPM-2.0-Headless.py vms hyperv-disable-tpm "Windows 11 Dev"
```

CLI output is JSON for scripting and monitoring. Run only the individual commands that require elevation as administrator; do not run the entire application elevated without a reason.

## 6. QEMU and Libvirt

The Virtual Machines page detects QEMU and Libvirt and lists domains when `virsh` is installed and the selected connection is accessible.

**Attach TPM 2.0** modifies the persistent libvirt domain definition to add an emulator-backed TPM 2.0 device. It does not start the VM. **Remove TPM device** removes the configured TPM element. Back up the domain XML before changing it and shut down the VM before changing persistent device configuration.

The host must have a compatible libvirt swtpm emulator package installed. Device model support depends on guest architecture, machine type, and installed QEMU/Libvirt versions. The application must not overwrite an existing TPM device automatically.

For direct QEMU integration, the backend can construct emulator chardev arguments. A running `swtpm` instance and its control socket are required. Keep all swtpm control and data sockets local; never expose them to an untrusted network.

## 7. Windows virtual TPM support

For Hyper-V guests, Virtual_TPM-2.0 uses the official Hyper-V cmdlets to list VMs and enable or disable a virtual TPM on supported Generation 2 virtual machines. The operation may configure a local key protector if none exists. This is a security-sensitive VM configuration change; protect and back up key protector material before migration or recovery operations.

The optional Windows software-TPM adapter can launch a trusted Windows-compatible `swtpm.exe` and bind its endpoint to loopback. It is intended for clients that explicitly support that endpoint/TCTI. It does **not** register a Windows TBS provider, emulate a firmware TPM, or make the host OS report a physical TPM.

## 8. Automatic startup and services

The Startup page records startup preferences; installing a privileged service is a separate, explicit administrator action.

### Linux systemd

Review the service template and installer before use:

```bash
sudo scripts/install_service_linux.sh
sudo systemctl enable --now opentpm.service
sudo systemctl status opentpm.service
```

The supplied service template uses a restricted service identity where supported. Review the project path, ownership of profile/state directories, and systemd sandbox settings for your distribution. To stop and disable:

```bash
sudo systemctl disable --now opentpm.service
```

### Windows Task Scheduler

Run an elevated PowerShell session after reviewing the script:

```powershell
.\scripts\install_service_windows.ps1
```

The script registers a startup scheduled task for the headless service. Review the executable path, account, ACLs, logging, and task privileges before enabling it on a production machine. SYSTEM privileges are not necessary for every software TPM operation; prefer least privilege.

## 9. Building standalone executables

Build on the target operating system. PyInstaller does not create a native Windows executable when run on Linux, or vice versa.

### Linux

```bash
python -m pip install pyinstaller
scripts/build_executables.sh
```

### Windows

```powershell
py -3 -m pip install pyinstaller
.\scripts\build_executables.ps1
```

The build scripts write `Virtual_TPM-2.0` (GUI) and `virtual-tpm-2.0-headless` (CLI) to `dist/` (with `.exe` suffixes on Windows). The source archive contains build scripts, not precompiled native `.exe` or ELF binaries. Test the resulting binaries on a clean machine of the target OS before distribution.

## 10. Configuration and data

- `config.json` is the main application configuration.
- `config/default.json` contains default settings.
- `data/profiles/<profile-id>/profile.json` stores profile metadata.
- `data/states/<profile-id>/` stores each profile's TPM state.
- `data/backups/` stores backups.
- `logs/` stores application logs.

The default backend is `auto`; remote connections are disabled; the engine is not started automatically by the GUI. Never copy, modify, or restore a TPM state directory while its TPM process is running. TPM backups may contain cryptographic keys and must be protected as secrets.

## 11. Security guidance

- Keep swtpm sockets bound to local interfaces only.
- Never share a profile state directory between profiles or concurrent processes.
- Back up state before reset, migration, or restoration.
- Do not use a software TPM as hardware-backed key storage.
- Do not modify BitLocker, Windows Hello, Secure Boot, firmware settings, or host TPM state automatically.
- Install services only after reviewing their privileges and filesystem access.
- Redact logs before sharing them; logs must not contain private key material.
- Use least-privilege accounts and restrict state-directory ACLs/permissions.

## 12. Antivirus alerts and possible false positives

Some antivirus products or endpoint security tools may occasionally flag Virtual_TPM-2.0 or its packaged executables as suspicious. This can be a **false positive**, but an alert should never be ignored without verification.

### Why can this happen?

- **PyInstaller packaging:** Standalone executables bundle Python and application dependencies. Some security products apply heuristic detection to packed or bundled executables.
- **Process creation:** The application may launch external tools such as `swtpm`, `virsh`, QEMU, or PowerShell. Programs that start other processes can receive additional scrutiny.
- **System administration features:** Optional service installation, startup task registration, and virtualization configuration require access to sensitive system areas. These behaviors can resemble actions performed by unwanted software.
- **Executable reputation:** Newly built or infrequently downloaded executables may have little reputation data available to cloud-based security services.
- **Unsigned binaries:** Locally built executables without a trusted digital signature may receive more warnings than signed software.

These characteristics can explain a heuristic alert; they do **not** prove that a detection is incorrect or that a file is safe.

### What should users do?

1. Verify that the application came from the expected project source.
2. Check the file's SHA-256 hash against a hash published by a trusted project release, if available.
3. Scan the file with the installed antivirus and, when appropriate, obtain a second opinion from a reputable security service.
4. Review the detection name and details before taking action.
5. Report a suspected false positive to the antivirus vendor for analysis.
6. Prefer running from the Python source in a controlled environment if a packaged executable cannot be verified.

**Do not disable antivirus protection, add broad exclusions, or run an unverified executable as administrator just to bypass a warning.** If a security product reports a confirmed threat, do not execute the file.

Project maintainers should consider reproducible builds, dependency review, release checksums, and code signing where appropriate. These practices can improve trust and reduce avoidable warnings, but they cannot guarantee that every antivirus product will accept every build.

## 13. Troubleshooting

- **`swtpm` not found:** install the package for your distribution or configure the trusted executable path through `OPENTPM_SWTPM`.
- **Permission denied on Libvirt:** configure the current user with the appropriate libvirt group or policy; avoid running the whole GUI as root.
- **Domain already has a TPM:** inspect the domain XML and decide whether to retain or intentionally replace the existing device. The application should not silently overwrite it.
- **No algorithms or PCR banks displayed:** query the running endpoint using `tpm2_getcap` and the correct TCTI. The UI intentionally does not fabricate capabilities.
- **Windows applications do not detect a TPM:** the swtpm adapter is not a Windows TBS provider. Use Hyper-V vTPM inside a supported guest or a platform-supported hardware/firmware TPM for host features.
- **GUI does not start:** verify Python includes Tkinter and that a graphical desktop session is available.
- **Antivirus warning:** follow the verification steps in Section 12 before deciding whether the alert is a false positive.

## 14. Known limitations and project status

- The Windows host does not receive a native TPM device or TBS provider from this application.
- Hyper-V vTPM management is separate from the Windows swtpm endpoint adapter.
- QEMU support includes discovery and argument generation; full lifecycle management of arbitrary standalone QEMU processes is not a complete VM manager.
- Libvirt operations depend on host packages, permissions, domain state, and supported XML features.
- Language selection is available, but detailed page content may not be fully translated.
- Native binaries are built locally with the provided build scripts; they are not bundled in the source ZIP.
- Platform-specific integration tests require real Linux/Windows hosts and virtualization stacks.
- Antivirus false positives may occur depending on the security product, packaging method, executable signature, and file reputation.

## 15. License

See `LICENSE`.
