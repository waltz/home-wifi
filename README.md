# Home Wifi

I was too cheap to pay for an eero subscription so I figured that managing my home network with ansible and openwrt was a wise choice. We'll, uh, see about that.

## Setup

1. **Install Ansible** - See the [official installation guide](https://docs.ansible.com/ansible/latest/installation_guide/)

2. **Create inventory file** with your device IPs:
   ```bash
   cp inventory.example inventory
   # Edit with your actual OpenWRT device IPs
   ```

3. **Enable SSH** on your OpenWRT devices and set up key-based authentication

## Usage

Apply configuration to all your OpenWRT devices:

```bash
bin/apply
```

## Notes

* I had to install `python3-light` to make ansible work.
* I had to install `wpad-openssl` to get WPA3 for the 6ghz band.

## TODO

* **Hardware-specific configurations**: Currently assumes all devices have identical hardware with the same WiFi device paths. Should be improved to handle different router models with varying radio configurations and hardware paths.
