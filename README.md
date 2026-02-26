# Azure Machine Configuration — Linux Container

[![Docker Pulls](https://img.shields.io/docker/pulls/petariv/azure-machine-config-linux?logo=docker)](https://hub.docker.com/r/petariv/azure-machine-config-linux)
[![Docker Image Version](https://img.shields.io/docker/v/petariv/azure-machine-config-linux?label=Docker%20Hub&logo=docker)](https://hub.docker.com/r/petariv/azure-machine-config-linux)
[![Build and Push](https://github.com/petarivanov-msft/azure-machine-config-container/actions/workflows/build-push.yml/badge.svg)](https://github.com/petarivanov-msft/azure-machine-config-container/actions/workflows/build-push.yml)

A pre-built Docker container for authoring **Azure Machine Configuration** (formerly Guest Configuration) policies on Linux. Eliminates the complex manual setup of PowerShell, OMI, and DSC modules required for Linux authoring.

> **Authoring toolkit:** See [azure-machine-config-linux](https://github.com/petarivanov-msft/azure-machine-config-linux) for example DSC configurations, CI pipeline, and end-to-end policy lifecycle scripts.
>
> **Windows authoring:** See [azure-machine-config-windows](https://github.com/petarivanov-msft/azure-machine-config-windows) — native PowerShell, no Docker required.

---

## What's Inside

| Component | Version | Purpose |
|-----------|---------|---------|
| Ubuntu | 22.04 LTS | Base OS |
| PowerShell | 7.5.x | DSC authoring runtime |
| OMI | 1.9.1 | Provides `libmi.so` for DSC on Linux |
| GuestConfiguration | 4.11.0 | Package, test, and publish policies |
| PSDesiredStateConfiguration | 3.0.0-beta1 | `Configuration` keyword + Linux resources |
| nxtools | 1.6.0 | Linux DSC resources (file, service, user, etc.) |
| Az.Accounts | latest | Azure authentication |
| Az.Storage | latest | Blob upload for packages |
| Az.Resources | latest | Policy definition management |

> OMI and the DSC `BaseRegistration` schemas are pre-configured so the `Configuration` keyword works out of the box — this is the tricky part of setting up Linux authoring manually (see [Compile Without Docker](#compile-without-docker) below).

---

## Quick Start

### Pull and run

```bash
docker pull petariv/azure-machine-config-linux
docker run -it --rm petariv/azure-machine-config-linux
```

You'll land in a `pwsh` shell at `/workspace` with all modules ready to use.

### Interactive shell

```bash
docker run -it --rm petariv/azure-machine-config-linux
```

### Compile a DSC configuration

```bash
# Mount a local directory and compile a config
docker run -it --rm \
  -v "$(pwd)":/workspace/configs \
  petariv/azure-machine-config-linux \
  pwsh -Command ". /workspace/configs/MyConfig.ps1"
```

### Build and test a Guest Configuration package

```bash
docker run -it --rm \
  -v "$(pwd)":/workspace/configs \
  petariv/azure-machine-config-linux \
  pwsh -Command "
    . /workspace/configs/MyConfig.ps1;
    \$pkg = New-GuestConfigurationPackage -Name MyConfig \
      -Configuration './MyConfig/localhost.mof' \
      -Path './output' -Type AuditAndSet -Force;
    Get-GuestConfigurationPackageComplianceStatus -Path \$pkg.Path
  "
```

### Mount your own configs

```bash
docker run -it --rm \
  -v "$(pwd)/my-configs":/workspace/configs \
  -v "$(pwd)/output":/workspace/output \
  petariv/azure-machine-config-linux
```

---

## Building Locally

```bash
git clone https://github.com/petarivanov-msft/azure-machine-config-container.git
cd azure-machine-config-container

docker build -t mc-authoring .

# Run the locally-built image
docker run -it --rm mc-authoring
```

The build takes ~5–10 minutes on first run (downloads ~600 MB of PowerShell modules).

---

## Compile Without Docker

The container exists because setting up the Linux authoring environment manually is non-trivial. If you need to run without Docker, here's what it takes:

### 1. Install PowerShell 7

```bash
sudo apt-get update
sudo apt-get install -y curl apt-transport-https software-properties-common
curl -sSL https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-jammy-prod jammy main" \
  | sudo tee /etc/apt/sources.list.d/microsoft.list
sudo apt-get update && sudo apt-get install -y powershell
```

### 2. Install OMI (provides `libmi.so`)

DSC on Linux requires OMI's `libmi.so` to be present in the PowerShell directory:

```bash
curl -sL "https://github.com/microsoft/omi/releases/download/v1.9.1-0/omi-1.9.1-0.ssl_300.ulinux.s.x64.deb" \
  -o /tmp/omi.deb
sudo dpkg -i /tmp/omi.deb

# Link libmi.so into the PowerShell directory
sudo ln -sf /opt/omi/lib/libmi.so /opt/microsoft/powershell/7/libmi.so
```

### 3. Install PowerShell modules

```powershell
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted

# Required: prerelease version for Linux support
Install-Module -Name PSDesiredStateConfiguration -RequiredVersion 3.0.0-beta1 `
  -AllowPrerelease -AllowClobber -Force -Scope AllUsers

Install-Module -Name GuestConfiguration -AllowClobber -Force -Scope AllUsers
Install-Module -Name nxtools -Force -Scope AllUsers
Install-Module -Name Az.Accounts -AllowClobber -Force -Scope AllUsers
Install-Module -Name Az.Storage -AllowClobber -Force -Scope AllUsers
Install-Module -Name Az.Resources -AllowClobber -Force -Scope AllUsers
```

### 4. Copy BaseRegistration schemas

This is the step that's easy to miss. The `Configuration` keyword in PSDesiredStateConfiguration 3.x looks for DSC schema files in `/etc/opt/omi/conf/dsc/configuration/BaseRegistration/`:

```bash
PSDSC_BASE="/usr/local/share/powershell/Modules/PSDesiredStateConfiguration/3.0.0/Configuration/BaseRegistration"
sudo mkdir -p /etc/opt/omi/conf/dsc/configuration/BaseRegistration
sudo cp -r "$PSDSC_BASE"/* /etc/opt/omi/conf/dsc/configuration/BaseRegistration/
```

Without this step, DSC compilation fails with cryptic errors about missing registration schemas.

---

## Docker Hub

Image: [`petariv/azure-machine-config-linux`](https://hub.docker.com/r/petariv/azure-machine-config-linux)

| Tag | Description |
|-----|-------------|
| `latest` | Latest stable build |
| `1.0.0` | Initial release |

---

## Related Repositories

| Repo | Description |
|------|-------------|
| [azure-machine-config-linux](https://github.com/petarivanov-msft/azure-machine-config-linux) | DSC configuration examples, CI pipeline, full policy lifecycle scripts |
| [azure-machine-config-windows](https://github.com/petarivanov-msft/azure-machine-config-windows) | Windows authoring environment (native PowerShell, no Docker) |
| [azure-machine-config-container](https://github.com/petarivanov-msft/azure-machine-config-container) | This repo — Docker container image |

---

## License

MIT — see [LICENSE](LICENSE)
