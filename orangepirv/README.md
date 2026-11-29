# Orange Pi RV (StarFive JH7110) GPU/HDMI kernel

Linux 7.3-rc5 with the JH7110 DC8200 HDMI and PowerVR BXE-4-32 GPU series
merged from domibel/linux (`jh7110_dc8200_hdmi_v7.3-rc5`,
`powervr_on_jh7110_visionfive2_v7.3-rc5`) on branch `test_gpu`.

History is rooted at a single Linux 7.3-rc5 commit (tag `v7.3-rc5-base`) so
the repository is self-contained; upstream patches keep their original authors.

## Files

- `kernel.config` — the `.config` the running 7.3.0-rc5-00039-g71b463170d73
  kernel was built from.
- `boot/extlinux.conf` — boot menu as last used (default `gpu` = 7.3,
  fallback `old-515` = vendor 5.15.0-starfive2), plus earlier backups.
- `boot/SHA256SUMS` — hashes of the kernel, initrd and DTB files that were on
  the boot partition, to check a restored card against.

## Config history

`kernel.config` is the `-opirv1` build (7.3.0-rc5-opirv1+). Compared with the
first 7.3 build it adds:

- LEDs with the heartbeat trigger (plus a DT change so the green LED blinks)
- `CONFIG_TUN=y` and WireGuard, for Tailscale
- nftables, NAT, legacy iptables, bridge netfilter and veth, for Tailscale
  and Docker
- cfg80211/mac80211 and brcmfmac (SDIO) for the AP6256 Wi-Fi
- zram

Not yet covered: Bluetooth (no DT node for the AP6256 UART side).

## Install (no initrd)

The `gpu-fixed` boot entry boots without an initrd, so `root=` must be a
PARTUUID: the kernel cannot resolve a filesystem UUID on its own. See
`boot/gpu-fixed.extlinux-entry`. Wi-Fi uses `brcm/brcmfmac43456-sdio.bin`
with `brcm/brcmfmac43456-sdio.xunlong,orangepi-rv.txt` (a copy of the vendor
`nvram_ap6256.txt`).

## Rebuild

    cp orangepirv/kernel.config .config
    make ARCH=riscv olddefconfig
    make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- -j$(nproc) Image dtbs modules
    make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- INSTALL_MOD_STRIP=1 INSTALL_MOD_PATH=<root> modules_install
