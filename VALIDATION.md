# Validation status

Local checks completed before the initial commit:

- `dpkg-buildpackage --no-sign --build=binary` produced the .deb, .changes
  and .buildinfo successfully, without installing anything.
- Extracted .deb source compiled against installed Ubuntu 7.0.0-38-generic
  headers; exported API symbol checks passed.
- The PKGBUILD package function staged the same module, DKMS configuration,
  hardware checker and systemd service as the .deb. Source SHA-256 hashes,
  shell syntax, versions, service/checker permissions and workflow YAML were
  checked.
- GitHub Actions jobs build natively in Debian, Ubuntu and Arch containers
  and compile against distribution headers. They have not run locally.
- Native Arch makepkg, real DKMS install/remove, boot activation and other
  kernels were not validated by the original author.

Hardware evidence from the investigation (not private files in this repo):

- Before: s2idle preparation successfully writes 0x00 to enable register
  0x1870, disabling GPE02; runtime restoration writes 0x04.
- After manual module load: preparation successfully writes 0x04 instead.
- User confirmed actual lid-opening wake with the original module source
  included here. Both the board and firmware version are guarded.
- Local extension 0.1.1 accepts FX607VJ BIOS 341. Tested on CachyOS
  kernel 7.4.0-1-cachyos-bore: the DKMS module loaded and logged
  "GPE02 wake mask armed; capability_added=1", and pressing a key on the
  internal keyboard woke s2idle. DKMS built for both the running
  7.4.0-1-cachyos-bore and 6.18.68-1-cachyos-lts kernels.
- Power-button wake, lid wake on BIOS 341, battery behavior and S0ix
  residency have not been separately verified.

No tests run by the packaging scripts automatically suspend the machine.
