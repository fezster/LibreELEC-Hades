# Intel DP HDR10+ implementation plan

Start from `26feac8107` on `fezster/LibreELEC-Hades` (`main`). Read the [hardware and deployment handoff](hdr10plus-intel-dp-handoff.md) for the probe patches, test evidence, and the OptiPlex boot setup.

## Goal and initial scope

Send real HDR10+ metadata from Kodi through the same DP-1 connection that passed the 4K probe. The OptiPlex 3050 has Intel HD 630 (display version 9) and a Synaptics `SYNAq` DP-to-HDMI converter. The TV reported HDR10+ and correct-looking colours at **3840×2160, 23.976 Hz, 12-bit RGB**.

The working packet layout uses AVI for BT.2020 RGB, the gamut metadata buffer for static PQ HDR, and the 36-byte VSC buffer for the complete 33-byte HDR10+ DisplayPort packet. The probes currently generate a fixed payload inside i915. Production playback must use Kodi's metadata and clear it when playback returns to ordinary HDR10 or SDR.

Keep the first implementation scoped to the tested Intel version 9, SYNAq, DP SST, PQ and BT.2020 RGB route. Leave broader hardware support for later validation. Use the existing `HDR10PLUS_VSIF` connector property and 27-byte blob format.

## Assignment 1 — Audit Kodi (read only)

Trace how Kodi discovers `HDR10PLUS_VSIF`, checks the EDID application version, and submits or clears the blob. Follow both native HDR10+ and Dolby Vision converted to HDR10+. Start with the GBM patches `kodi-9281`, `kodi-9335`, and `kodi-9466`.

Check whether the Intel HDMI VIC workaround in `kodi-9466` applies to DP-1 and whether that affects the first commit. Report exact files and functions, whether the kernel change alone is sufficient, and the smallest Kodi edit if one is required. Leave edits for a follow-up assignment if the audit finds a blocker.

## Assignment 2 — Expose and validate the DRM property

Reuse the DRM property and blob handling from [linux-9952](../projects/Generic/patches/linux/linux-9952-drm-hdr10plus-vsif-the-hdr10-vendor-infoframe-of-each-frame.patch). Use the i915 HDMI path in [linux-9954](../projects/Generic/patches/linux/linux-9954-drm-i915-hdr10-vendor-infoframe-over-hdmi-where-the-hdmi-one-says-nothing.patch) as a reference for property attachment and validation.

Define where the property is exposed on i915 DP SST. At atomic check time, validate the current converter, HDR10+ EDID application version, mode and output format, and availability of the packet slots. Account for hotplug between detection and commit. Keep the property clear operation and ordinary HDR10, SDR, and native Dolby Vision usable on ineligible routes.

**Deliverable:** a driver patch that establishes the capability and acceptance rules. Treat this as an intermediate patch until assignment 3 wires up actual transmission.

## Assignment 3 — Send the real blob

Start from the [VSC probe](../projects/Generic/patches/linux/default/9888-i915-hdr10plus-vsc-probe.patch) and [AVI probe](../projects/Generic/patches/linux/7.4-rc7/0001-i915-hdr10plus-vsc-probe-bt2020-avi.patch). Replace the fixed payload in the production route with the submitted `hdr10plus_vsif` blob. Pack it with `drm_hdr10plus_dp_sdp_pack()` and keep the verified AVI, gamut and VSC slot assignment.

Represent the computed packet in i915 state and account for it in hardware readback and state comparison. Preserve all 27 payload bytes, including the graphics overlay and no-delay flags in the final byte. Keep the synthetic packet out of normal playback. Remove the probe code if the production route supersedes it.

**Deliverable:** the first accepted Kodi blob is sent with static PQ and BT.2020 intact. Include the expected logs for the first successful commit and for rejection.

## Assignment 4 — Update and clear metadata during playback

Trace the existing `drm_connector_atomic_hdr10plus_vsif_equal()` handling in `intel_atomic.c` through the DP fast update path in `intel_ddi.c` and `intel_dp.c`. Make the packet follow the commit for its frame. Subsequent blob changes within the same output mode should avoid a full modeset.

Handle blob removal, seeks, stop, mode changes, and hotplug. Restore normal VSC colour signaling when HDR10+ releases the slot. Keep existing HDMI and Dolby Vision packet handling intact.

**Deliverable:** two different blobs take effect in sequence with stable output, and clearing the blob stops the HDR10+ signal without leaving stale packet state.

## Assignment 5 — Build and verify on the OptiPlex

Build only Linux as a regular user, following the workspace instructions. A full image build requires the user's explicit opt-in.

```sh
PROJECT=Generic ARCH=x86_64 ./scripts/build_mt linux
```

Use the [handoff](hdr10plus-intel-dp-handoff.md#build-and-deployed-state) for the matching release and public module certificate checks. Stage a separate test kernel and keep **Run** as the stock default. Coordinate the reboot and TV checks with the user.

Test native HDR10+ and a Dolby Vision Profile 8.1 clip (base-layer compatibility 1), with **Send it as HDR10+ where the display takes it** enabled and **As the settings say** selected for the video. Profile 8.0 (compatibility 0) is not eligible for Kodi's existing Dolby Vision-to-HDR10/HDR10+ reconstruction; use a different clip if testing conversion. Also select **Dolby Vision as HDR10+** explicitly to exercise the per-video rebuild path. Collect kernel/Kodi logs and TV input status, then test seeking, stopping, and switching to plain HDR10 and SDR.

**Acceptance:** Kodi and the TV report HDR10+, the picture looks right at 4K/23.976 and 1080p/24, and the logs or packet readback show changing HDR10+ payloads during playback. Confirm that payload updates do not require full modesets and that playback stop clears HDR10+ signaling.

## Assignment order

- Run assignment 1 in parallel with assignment 2.
- Run assignments 2, 3, and 4 in order. They share i915 connector state and packet code.
- Prepare the verification checklist in parallel, then run assignment 5 on the combined build.
- Assign a Kodi patch only if the audit finds a concrete blocker. Keep all agent changes local unless the user explicitly asks to push them.

## Implementation and validation status

- The [i915 patch](../projects/Generic/patches/linux/7.4-rc7/0002-i915-hdr10plus-vsif-over-tested-dp-converter.patch) uses Kodi's existing property and blob handling. It accepts eligible modes at any resolution and refresh rate. The AVI InfoFrame uses VIC 0 for non-CTA modes. That case awaits live testing.
- At 3840×2160, 23.976 Hz, 12-bit RGB, a dual Profile 8.1 and HDR10+ clip played with its embedded HDR10+ metadata. Seeking produced new payloads without a full modeset. Stopping cleared the DRM blob and the TV badge. Selecting **Dolby Vision as HDR10+** for the same clip rebuilt the Dolby Vision picture and generated changing HDR10+ metadata. Kodi summaries for a separate Profile 8.0 file reported HDR10+ and later ordinary PQ during the same playback. The reason for that change remains unverified.
- At 1920×1080, 24 Hz, 12-bit RGB, Kodi converted a Dolby Vision Profile 5 clip to HDR10+ and the TV confirmed HDR10+. The kernel matched both AVI VIC 32 and changing HDR10+ SDP payloads on raw readback. Kodi cleared HDR signaling on return to the 1080p/60 menu.
- Atomic checks still require the Intel display-version-9 SYNAq DP SST route, HDR10+ v1, PQ, BT.2020 RGB, at least 10 bits per component and compatible packet slots. A separate 3840×2160, 60 Hz test negotiated 8-bit output and fell back to ordinary PQ. Other adapters and hotplug transitions await hardware validation.
- The tested kernel is installed at `/flash/KERNEL.hdr10plus-dp` (SHA-256 `3f95ebe92347cb16d4c4938479cbc6d61c4124078cb70347be685ddb5896a777`). **HDR10+ DisplayPort/HDMI Patch** is first in GRUB and boots by default after 15 seconds. **Run** boots the stock kernel. The prior HDR10+ kernel is backed up at `/storage/hades-hdr10plus-vic-any-20261223/KERNEL.before`.
- The MSA fix followed that deployment. It clears the DisplayPort VSC colour flag when real HDR10+ moves BT.2020 signalling into AVI. The Linux package builds with the fix. Deployment and live verification of the transition back to ordinary HDR10 are pending.
