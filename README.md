# Raspberry Pi Zero-Touch Bootstrap (Cloud-Init)

Spin up Raspberry Pi lab runners with zero manual setup.

## What this does

On first boot, each Pi will:
- Create a `pi` user with one or more SSH public keys
- Install base packages (`git`, `avahi-daemon`)
- Generate a unique hostname from hardware serial
  - Format: `<prefix>-<last6_serial>` (default: `labpi-abc123`)
- Enable `.local` hostname resolution (mDNS)
- Use a locally injected config file (`/etc/lab-bootstrap.env`)
- Clone a configurable GitHub repo and run `setup.sh`
- Mark itself as provisioned (runs once)

## Result

```bash
ssh pi@labpi-abc123.local
