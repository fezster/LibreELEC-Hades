# HDR10+ over Intel DisplayPort with a Synaptics converter

This handoff records the original fixed-metadata probes on 2026-12-23. The OptiPlex delivered HDR10+ and BT.2020 at 3840×2160, 23.976 Hz, over DP-1. The later i915 implementation sends Kodi's metadata and has also been verified at 1920×1080, 24 Hz. See the [current implementation and validation status](hdr10plus-intel-dp-implementation-plan.md#implementation-and-validation-status) for the deployed kernel and playback results.

## Machine and initial diagnosis

- Build workspace is `LibreELEC-Hades` on `main`. The probes start from commit `221ceeda886afcf69747b9f8226c9f792a3f68d2` and are recorded in `26feac8107`. The target is `PROJECT=Generic ARCH=x86_64`, kernel `7.4.0-rc7`, Hades 2.0.1.
- The target is `root@optiplex3050` over SSH. It is a Dell OptiPlex 3050 Micro with a Core i3-7100T and Kaby Lake HD Graphics 630 (Intel display version 9). It runs LibreELEC from the Lexar USB drive in UEFI mode. Its Ubuntu boot has a separate trusted SSH host key. Keep both host keys.
- Active connector: i915 `DP-1`, DRM subconnector HDMI. Intel logs a converter identified as `SYNAq`, OUI `90-CC-24`, hardware 1.0, firmware 7.2, DPCD 1.4. This branch identifier matches the Synaptics VMM7100 in a [Linux driver report](https://lore-kernel.gnuweeb.org/intel-gfx/20260610174807.6231-2-alexander.kaplan%40sms-medipool.de/). [Synaptics lists HDR10+ transport for the VMM7100](https://www.synaptics.com/products/video-interface-ics).
- The TV's 256-byte EDID advertised HDR10+ application version 1 (vendor video OUI `90-84-8B`) and static PQ HDR. It had no Dolby Vision video block. The Dolby OUI seen elsewhere in the EDID belonged to the Dolby audio block. The converter test reported `nodv`, and native Dolby Vision remained unavailable even with the converter setting enabled.
- Kodi's saved per-video **Dolby Vision as HDR10** choice forced plain HDR10. **As the settings say** clears this override. **Settings → System → Dolby Vision → Send it as HDR10+ where the display takes it** was enabled. With the override cleared, Hades reported that its HDR10+ capability check failed. `modetest -c` confirmed that i915 did not expose `HDR10PLUS_VSIF` on DP-1 despite the TV EDID advertising HDR10+.
- [Hades issue #27](https://github.com/hadesdevls/LibreELEC-Hades/issues/27) discusses native Dolby Vision through an active converter. The **Dolby Vision through a display converter** option is under **Settings → System → Dolby Vision** at Expert level in this build. It enables the Dolby Vision tunnel. A [CB1 report on a similar 3050](https://forum.libreelec.tv/thread/30362-x86-64-libreelec-x-cb1-builds-dolby-vision-fel-hdr10-and-full-3d/?postID=211009) reproduced the HDR10+ capability gap with a VMM7100.
- The user requires the current DP path and existing hardware. Native HDMI and passive DP++ were discussed and left untested. The earlier categorical HDMI 1.4 rejection was too broad. In the existing i915 HDMI code the SCDC check concerns the sink when substituting a CTA VIC for a legacy HDMI VIC. That HDMI path is outside this task.

## Why the probe works

A full HDR10+ vendor SDP is 33 bytes: four DP header bytes, two bytes for InfoFrame version and length, and a 27-byte payload. The existing Dolby Vision DP tunnel uses the 32-byte gamut metadata DIP and omits its reserved, checked-zero final payload byte. In HDR10+, that byte carries the graphics overlay and no-delay flags. Intel's [Kaby Lake display manual, pp. 176–177](https://kiwitree.net/~lina/intel-gfx-docs/prm/kbl/intel-gfx-prm-osrc-kbl-vol12-display.pdf#page=190) shows a separate VSC buffer with 36 writable bytes. Static HDR metadata can stay in the gamut metadata buffer.

| Probe | Change | Observed outcome |
| --- | --- | --- |
| [VSC transport](../projects/Generic/patches/linux/default/9888-i915-hdr10plus-vsc-probe.patch) | Adds opt-in `i915.hdr10plus_vsc_probe=1`, scoped to display version 9, SYNAq, and PQ on the DP path. Programs a synthetic HDR10+ SDP in the VSC buffer using software header and data. Reads the full buffer back. | Normal 4K playback logged `HDR10+ VSC probe skipped: VSC is in use` because BT.2020 RGB colour signaling occupied the VSC slot. A standalone DRM colour-bars pattern at 1080p60 with `Colorspace=Default` and a PQ static HDR blob freed the slot. The driver matched all bytes and the TV reported **HDR10+**. Kodi was restarted when the pattern ended. |
| [BT.2020 through AVI](../projects/Generic/patches/linux/7.4-rc7/0001-i915-hdr10plus-vsc-probe-bt2020-avi.patch) | On an eligible PQ RGB mode with BT.2020, builds a separate AVI InfoFrame carrying BT.2020, the CTA VIC and the requested RGB range. Reuses Hades' DP AVI SDP packet writer. Prevents the DP MSA from delegating colour signaling to VSC on that mode. The synthetic HDR10+ packet goes in VSC and the static PQ packet stays in the gamut metadata buffer. | During normal Kodi playback of the Dolby Vision Profile 8 sample, i915 logged both packets at **3840×2160 @ 23.976 Hz, 12-bit RGB**. The TV reported **HDR10+** and the picture looked right. The second patch is in the kernel version directory so it applies after Generic's default patch series, including the HDR10 depth guard. |

Confirmed log lines from the second boot:

```text
HDR10+ VSC probe: BT.2020 AVI VIC 93, header 82 02 0d 00, colour byte 0x64
HDR10+ VSC probe: readback matched, header 00 81 1d 4c, PB27 0x40
HDR output: HDR10 goes out as RGB at 12 bits in 3840x2160 @ 23.976 Hz
Playback summary of video 1: Dolby Vision, P8; the display is sent pq (12 bits)
```

Kodi describes its own HDR10 output because the probe adds a fixed packet inside i915. The TV's reported HDR10+ mode confirms it received the packet across the link. The colour check was visual. Playback with changing metadata, other modes and connectors, and transitions between output modes still need verification.

## Build and deployed state

Build only the kernel package, from the workspace as a regular user:

```sh
PROJECT=Generic ARCH=x86_64 ./scripts/build_mt linux
```

- Both probe builds completed. The second build log is `/tmp/hades-vsc2-build.A7UFnd`. The live Linux worker log in this build is `build.LibreELEC-Generic.x86_64-13.0-devel/.threads/logs/94.log`. The initial build bootstrapped 94 package steps. A warm build reuses the toolchain and ccache. Ubuntu host dependencies reported by `checkdeps` were installed. Savannah's configtools download failed, and the archive recreated from the pinned Yocto mirror commit matched the recipe's SHA-256. The verified archive is in the normal source cache.
- i915 is built in. The test kernel was verified against the installed kernel release and config. It also includes the **public certificate** extracted from the original image and matched to the installed modules. This keeps those original modules trusted under kernel lockdown. The temporary version-specific kernel config override was removed after staging. The build-only config and public certificate are in `/tmp/hades-vsc-stage.39HZIN/`; reuse that override if building a kernel to boot with this same installed SYSTEM. A build for general distribution should use the repo's normal module signing workflow. The `/tmp` paths are local and may disappear after a host reboot.
- The second kernel was copied to `/storage/hades-vsc-avi/KERNEL`, then installed as `/flash/KERNEL.vsc-avi`. Verified staging hashes and the generated menu are in `/tmp/hades-vsc2-stage.zHUIhc/`. The initial probe is still at `/flash/KERNEL.vsc-probe`. The stock `/flash/KERNEL` and `SYSTEM` are intact.
- The machine is currently running `BOOT_IMAGE=/KERNEL.vsc-avi` with `i915.hdr10plus_vsc_probe=1`. GRUB at `/flash/EFI/BOOT/grub.cfg` uses the restored Hades graphical theme with a 15-second timeout. **Run** stays first and is the default. **HDR10+ AVI probe** is second and has a dedicated `hades-hdr10plus-avi` icon in all 16 theme resolutions. The theme renders labels as icons, so the custom image is required. Backups in the same directory: `grub.cfg.before-graphical-avi` is the text-menu fallback, `grub.cfg.before-avi` is the first probe menu, and `grub.cfg.vsc-original` is the original graphical menu without a probe.
- The user chose **Start without the seal every time** through Hades' UI during testing after the live boot partition write was refused. Restore the user's preferred seal setting through the normal maintenance workflow when testing is complete. Select **Run** to return to the stock kernel. Keep the HDMI/DP wiring as it is.

## Resume here

1. Replace the synthetic data on the verified route with the existing DRM `HDR10PLUS_VSIF` blob. Hades already has the DRM blob and SDP packer in [linux-9952](../projects/Generic/patches/linux/linux-9952-drm-hdr10plus-vsif-the-hdr10-vendor-infoframe-of-each-frame.patch). Kodi already generates HDR10+ data for Dolby Vision conversion and consumes that property. See the existing [Intel HDMI implementation](../projects/Generic/patches/linux/linux-9954-drm-i915-hdr10-vendor-infoframe-over-hdmi-where-the-hdmi-one-says-nothing.patch), `intel_atomic.c`, `intel_dp.c`, `intel_ddi.c`, and `intel_hdmi.c` in the unpacked kernel.
2. Expose the property on supported DP connectors and validate at atomic check time that the active output actually has the verified converter, an HDR10+ sink, and a compatible mode. Start with the tested version 9 SYNAq SST PQ/BT.2020 RGB route and independent AVI, gamut and VSC packet slots. Guard against native Dolby Vision, VSC ownership conflicts and unsupported modes. Handle fast updates to the blob, removal of the blob, seeks, exits, modesets and hotplug. Restore ordinary VSC colorimetry when HDR10+ is no longer in use.
3. Test a native HDR10+ clip and the same Dolby Vision Profile 8 clip. Check the selected property, changed payloads as scenes progress, TV HDR10+ indication, BT.2020, picture colours and clean fallback to HDR10 and SDR. Check kernel DRM state comparisons and verify that deleting the metadata stops HDR10+ output. The TV badge alone cannot establish that the metadata changes.

Useful commands from the Ubuntu build host:

```sh
tail -F build.LibreELEC-Generic.x86_64-13.0-devel/.threads/logs/94.log
ssh root@optiplex3050 'journalctl -kf -g "HDR10\+ VSC probe"'
ssh root@optiplex3050 'tail -F /storage/.kodi/temp/kodi.log'
ssh root@optiplex3050 'modetest -c'
```
