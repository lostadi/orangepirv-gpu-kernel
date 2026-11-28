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

## Known gaps in this config

- No LED subsystem (`CONFIG_NEW_LEDS` unset): the green status LED never
  blinks under this kernel even when it is fully up. Only the red power LED
  is lit. Check boot with HDMI, serial (ttyS0 115200) or SSH instead.
- `CONFIG_TUN` unset: Tailscale cannot start.

## Rebuild

    cp orangepirv/kernel.config .config
    make ARCH=riscv olddefconfig
    make ARCH=riscv -j$(nproc) Image dtbs modules
