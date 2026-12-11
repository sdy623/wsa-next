# USB integration | review evidence

Both patches apply independently to [upstream 56c7d60](https://github.com/wesmar/wsa-next/commit/56c7d607ae44bfb4e04c0988be7c91bc6ca606cd). For a combined build, apply both to that base, **not** to the old PR branches.

| Review | Tested source revision | Patch |
|---|---|---|
| [Android #157](https://github.com/wesmar/wsa-next/pull/157) | [0afcbf3](https://github.com/sdy623/wsa-next/commit/0afcbf37ff48517d2b6cc9ef450f8b5ec80cde7f) | [Guest and kernel](157-android-vsock-vhci.patch) |
| [Windows #158](https://github.com/wesmar/wsa-next/pull/158) | [2fa99cf](https://github.com/sdy623/wsa-next/commit/2fa99cf05bc2d289a6907e721442286a02d1009b) | [Native host and UI](158-windows-native-usb.patch) |

## What ran on the revised code

The Windows and guest tests used separate peers. They have not yet run together over Hyper-V. The three panels below summarize selected local test output.

### Windows: physical FIDO HID

A local AF_UNIX test peer drove the C++ exporter. A non-elevated open failed with Windows error 5. With elevation, the physical YubiKey echoed the CTAPHID_INIT nonce and the handle could be reopened after disconnect. This exercises interrupt I/O without an account or a WebAuthn assertion.

![Windows hardware test summary](key.png)

### Guest: kernel and importer

A diskless x64 QEMU guest used the production import routine, the matched kernel modules and an AF_VSOCK CID_LOCAL peer. A synthetic device reached configuration 1 and disappeared on EOF. The two speed warnings appeared during full-speed enumeration.

![VHCI log excerpt](vhci.png)

### Guest: policy

An adapted Android 15 / vendor 33 fixture passed 17 offline access-vector checks. Check the effective labels and AVCs again on a booted Enforcing image.

![Offline policy summary](policy.png)

## Earlier transport: WSA screenshots

These are actual USBDevInfo screenshots from a separate **ADB-assisted USB/IP** run on a SukiSU kernel. The earlier implementation exposed the composite device; the revised host exposes only the selected FIDO function for this key. The three interfaces below are therefore **not** the expected v2 layout. Device path, serial and stable identity are masked.

![USBDevInfo showing a physical YubiKey in WSA](wsa-usbdevinfo.png)

USB access was granted to USBDevInfo. After disconnect, Windows reported the key as not shared and WSA debugging was off.

![USBDevInfo showing three interfaces and Android USB permission](wsa-permission.png)

## Remaining integration checks

Use a trusted host and matching cataloged disks with debugging off. Verify the real Hyper-V stream, Enforcing policy, USB permission denial and grant, CDC-ACM loopback, an isolated FIDO assertion, picker close/reopen, manual disconnect, unplug during I/O and VM shutdown. Check Windows handle release and manual reconnection after each teardown.
