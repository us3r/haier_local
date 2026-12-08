# Haier AC Local (uSDK) for Home Assistant

Local control (no cloud, no account) of Haier air conditioners whose Wi-Fi module
speaks the plaintext uSDK protocol on TCP port **56800** (e.g. `uplus-haier-ac-*`).

- `climate` entity: on/off, mode (auto/cool/heat/fan/dry), target temperature,
  fan (auto/low/medium/high/quiet/turbo), vertical swing. On e_2.3.12 *quiet* is the lowest fan speed
  (identical to *low*, as set by the remote); *turbo* is untested
- Local polling every 30 s; one short TCP connection per operation

## Install
HACS -> Custom repositories -> add this repo (Integration), or copy
`custom_components/haier_local` to your HA `config/custom_components`, restart HA.
Then Settings -> Devices & Services -> Add Integration -> *Haier AC Local*:
name, IP address, MAC address.

## Compatibility
Tested with a SmartAir2 unit whose Wi-Fi module runs firmware **e_2.3.12** (plaintext protocol): status and
commands work. A unit on firmware **e_2.5.14** accepts the TCP connection on port 56800 but resets it as soon as
a plaintext request arrives: newer modules encrypt the LAN protocol and are not supported here.
The firmware version is shown in the Haier app (device details).

## Recommended: block the module's internet access
Once the unit works locally, consider blocking its Wi-Fi module from the internet in your router/firewall:

- **Firmware updates.** The module receives firmware from Haier's cloud. An update to an encrypting firmware
  (e_2.5.x) would silently end local control. A module without internet access cannot be updated.
- **No cloud dependency.** Local control on TCP 56800 does not need the internet; Home Assistant keeps working.
- **How.** Block the module's **device (MAC/IP)** from the WAN, e.g. a firewall rule "this client → internet: block".
  Give the module a fixed DHCP lease first, because the integration stores its IP address.
  DNS-based blocking is not enough: these modules connect to hard-coded IP addresses.
- **Trade-off.** The Haier phone app can no longer reach the unit (remote control from the app stops working),
  and the unit will not get any future fixes from Haier.

## Notes
- The module serves one TCP client at a time: close the Haier phone app.
- Modules that encrypt the LAN protocol (require a cloud "localkey") are not supported.
- Status/command layout follows
  [bwitosze/haier-smartair2-cloud-for-homeassistant](https://github.com/bwitosze/haier-smartair2-cloud-for-homeassistant) (MIT).
- Unofficial; not affiliated with Haier. Use at your own risk.
