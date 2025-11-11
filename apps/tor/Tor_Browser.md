# Tor Browser Sandbox Warning

## Issue Summary

**Date observed:** November 10 2025  
**System:** Debian sid (forky) kernel 6.17.6+deb14-amd64  
**Application:** Tor Project Firefox 140.4.0esr

When launching Tor Browser, the following warning appeared:

### Case 1 – Firefox-style warning
> “Some of Firefox’s security features may offer less protection on your current operating system. <u>[How to fix this issue](https://support.mozilla.org/en-US/kb/linux-security-warning)</u>”

### Case 2 – Tor Browser-specific warning
> “Some of Tor Browser's security features may offer less protection on your current operating system. <u>[How to fix this issue](https://support.mozilla.org/en-US/kb/linux-security-warning)</u>”

Both messages relate to Linux sandboxing restrictions — the browser is notifying that certain security layers are disabled due to kernel or AppArmor configuration.

---

## Root Cause

Firefox ESR's **same sandbox architecture** relies on:

- **User namespaces** (`kernel.unprivileged_userns_clone`)
- **AppArmor profiles** (to safely allow user namespaces under policy control)

### - If `kernel.unprivileged_userns_clone=0`
Linux disallows unprivileged processes from creating user namespaces, breaking Firefox’s sandbox initialization.  
→ Triggers the **Firefox security warning**.

### - If AppArmor is enabled but no profile covers Tor Browser
Tor Browser cannot start its sandbox under an AppArmor label.  
→ Triggers the **Tor Browser security warning**.

---

## Verification

Check sandbox level inside Tor Browser:
1. Go to `about:support`.  
2. Locate `Sandbox` → `User Namespaces`.  
If the value is `false`, user namespaces are disabled.

---

## Resolution Steps
Enable unprivileged user namespaces temporarily by running:
```bash
sudo sysctl -w kernel.unprivileged_userns_clone=1
```
To make this permanent, add the following line to `/etc/sysctl.conf`:
```conf
kernel.unprivileged_userns_clone=1
```
This should resolve the Firefox security warning. To address the Tor Browser-specific warning, create an AppArmor profile for Tor Browser:
```bash
sudo vim /etc/apparmor.d/torbrowser-local
```
with the following content (replace `<path_to_tor_browser>` with the actual installation path):
```plaintext
abi <abi/4.0>,
include <tunables/global>

profile torbrowser-local
/<path_to_tor_browser>/Browser/firefox.real
flags=(unconfined) {
	userns,
	include if exists <local/firefox>
}
```
Then, load the profile:
```bash
sudo systemctl restart apparmor.service
```
After applying these changes, restart Tor Browser to verify that the warnings no longer appear.
