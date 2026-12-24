# Getting HDR10+ from DisplayPort to HDMI on Intel display 9

## The basics

Video travels with metadata that tells the display how to interpret it. HDMI carries this metadata in InfoFrames, including AVI (colour and video format), static HDR (mastering and luminance information), and dynamic HDR such as HDR10+. Dolby Vision has its own signaling and metadata path.

DisplayPort carries metadata in Secondary Data Packets (SDPs). For this route, the Intel GPU sends the packets over DP and the active DP-to-HDMI converter translates them into HDMI signaling for the TV. The GPU programs packet data into hardware DIP buffers.

| Intel packet buffer | Capacity | Usual purpose |
| --- | ---: | --- |
| GMP | 36 bytes | Gamut metadata; used by this i915 generation for static HDR metadata |
| VSC | 36 bytes | DP color description |
| AVI | 32 bytes | AVI information |

These are hardware buffer capacities, not the size of the metadata payload itself.

## What the other packet slots do

The names below are i915's transmitter packet types. They describe hardware programming paths, not a universal one-slot-per-HDMI-or-DP-packet rule. The exact buffers and packet types available depend on the display generation and whether the link is HDMI or DisplayPort.

| Slot/type | Typical role | Notes for this machine and route |
| --- | --- | --- |
| AVI (32-byte buffer) | HDMI AVI InfoFrame: video format, aspect ratio, colorimetry, range and related picture signaling | The patch puts BT.2020 RGB signaling here while VSC carries HDR10+. |
| GMP (36-byte buffer) | Gamut metadata packet / DP SDP | On display version 9, i915 uses this path for static HDR metadata. It remains available while HDR10+ uses VSC. |
| VSC (36-byte buffer) | DP VSC SDP: pixel encoding and colorimetry; also supports DP-specific signaling variants, including PSR-related and stereo/3D information | Normally carries the DP color description. The HDR10+ patch temporarily uses its buffer for the HDR10+ SDP and relocates BT.2020 RGB signaling to AVI. |
| VS (32-byte buffer) | HDMI Vendor Specific InfoFrame | Used for vendor-defined HDMI signaling such as HDMI-side Dolby Vision or HDR10+. For this active DP converter path, i915 programs DP packets and the converter translates them; do not assume the HDMI VS slot is the buffer used by the patch. |
| SPD (32-byte buffer) | HDMI Source Product Description InfoFrame | Identifies the source/vendor/product. It is separate from HDR metadata. |
| GCP | HDMI General Control Packet | Carries control information such as color depth and AV mute. It is a control packet, not a descriptive metadata InfoFrame. |
| PPS (132-byte buffer when supported) | DP DSC Picture Parameter Set SDP | Carries DSC compression parameters. This larger packet type is supported only on suitable newer display engines; it is not part of this Kaby Lake HDR10+ route. |

Audio packets use separate audio packet programming and are not entries in this video DIP slot list.

For the register names and buffer sizes, see the [Kaby Lake display programming manual, VIDEO_DIP sections](https://kiwitree.net/~lina/intel-gfx-docs/prm/kbl/intel-gfx-prm-osrc-kbl-vol12-display.pdf#page=190). For the matching Linux v7.4-rc7 implementation, see the [i915 register definitions](https://github.com/torvalds/linux/blob/v7.4-rc7/drivers/gpu/drm/i915/display/intel_display_regs.h), [HDMI packet handling](https://github.com/torvalds/linux/blob/v7.4-rc7/drivers/gpu/drm/i915/display/intel_hdmi.c), [DisplayPort packet handling](https://github.com/torvalds/linux/blob/v7.4-rc7/drivers/gpu/drm/i915/display/intel_dp.c), and [DIP helper declarations](https://github.com/torvalds/linux/blob/v7.4-rc7/drivers/gpu/drm/i915/display/intel_dip.h). The local Hades HDR10+ behavior is in [the display-version-9 patch](../projects/Generic/patches/linux/7.4-rc7/0002-i915-hdr10plus-vsif-over-tested-dp-converter.patch).

## What each label carries

These are the HDMI metadata payloads before DisplayPort wraps the HDR10+ data. The field names below are a high-level guide, not a substitute for the relevant specifications.

| Label | Payload | What it describes |
| --- | ---: | --- |
| Static HDR (HDR Static Metadata InfoFrame) | 26 bytes | EOTF, mastering display primaries and white point, mastering luminance, and content light levels when supplied |
| HDR10+ VSIF | 27 bytes | HDR10+ identifier and application metadata, including per-scene tone-mapping information |
| Dolby Vision vendor signaling | Varies by mode | Dolby Vision mode signaling; for standard TV-led DV, dynamic metadata is carried in the video stream, while LLDV uses a different path |

The HDR10+ payload includes a three-byte HDMI vendor OUI. The patch checks its expected payload size and OUI, then the HDR10+ version/profile signaling needed by this route; it does not validate every metadata field.

```mermaid
flowchart LR
  S[Static HDR\n26-byte payload\nMastering display and content light data]
  H[HDR10+ VSIF\n27-byte payload\nVendor ID and dynamic tone-mapping metadata]
  D[Dolby Vision\nMode signaling\nTV-led dynamic metadata usually travels in the video stream]
```

This is a conceptual comparison of what the labels describe. It does not show every field or imply that the formats use the same metadata layout.

## HDR10+ packet size over DP

For DisplayPort, the driver places the 27-byte HDR10+ payload in an SDP with a four-byte SDP header and two data-prefix bytes. That makes 33 meaningful bytes in total; the VSC buffer has room for 36 bytes. The two data-prefix bytes carry the SDP version and payload length, leaving three padding bytes in the buffer.

This is six bytes more than the 27-byte payload: four SDP header bytes plus two data-prefix bytes. It is not six bytes of extra HDR10+ metadata.

This HDR10+ driver change does not convert Dolby Vision metadata into HDR10+.

## What the code change does

The ordinary DP VSC packet carries color information, but its 36-byte buffer is also used for the HDR10+ SDP on this route. While HDR10+ is active, the patch puts BT.2020 RGB color signaling into the AVI InfoFrame, sends the HDR10+ payload through VSC, and leaves static HDR metadata in GMP. When HDR10+ stops, normal VSC color signaling can resume.

| Packet buffer | Normal HDR10 route | HDR10+ route |
| --- | --- | --- |
| MSA color selection | Colorimetry can come from VSC | The VSC color selection is cleared when PSR is inactive |
| AVI | Normal AVI data | AVI carries BT.2020 RGB signaling |
| GMP | Static HDR metadata | Static HDR metadata remains in place |
| VSC | DP color description | HDR10+ SDP |

```mermaid
flowchart LR
  subgraph Normal[Normal HDR output]
    N1[AVI: regular video information]
    N2[GMP: static HDR]
    N3[VSC: color description]
    NM[MSA: color can come from VSC]
  end
  subgraph Plus[HDR10+ route]
    P1[AVI: BT.2020 RGB]
    P2[GMP: static HDR remains]
    P3[VSC: HDR10+ SDP]
    PM[MSA: VSC color selection cleared when PSR is inactive]
  end
  N3 -->|move BT.2020 color signaling| P1
```

The kernel sends the HDR10+ payload provided by the display pipeline. Playback software must provide that payload; the kernel patch alone does not make HDR10+ from a Dolby Vision source. Whether a particular file is output as HDR10+ depends on the source metadata and the playback/display pipeline's decisions.

## Conditions checked by the patch

This is a deliberately narrow route. The atomic check accepts the HDR10+ property only when the route is an external SST DisplayPort connection on Intel display version 9 and the converter reports the expected Synaptics identity (`OUI 90:CC:24`, device ID `SYNAq`). It also requires the sink to advertise HDR10+ version 1, PQ signaling, BT.2020 RGB, RGB output and sink formats, at least 30 bits per pixel (10 bits per component), and available packet slots. Interlaced and 3D modes, PSR, MST, and the standard Dolby Vision laboratory mode are excluded.

Those checks describe this patch, not a general guarantee for all DP-to-HDMI adapters. The tested setup used a Cable Matters DP-to-HDMI adapter whose DP side reports the expected converter identity and an HDR10+ capable display. Another adapter must be checked for the same identity and behavior.

## Driver programming and verification

The driver computes the AVI and HDR10+ packet state, writes the relevant hardware buffers, and reads back the programmed packet state for fastset handling and debug logging. Programming/readback confirms what the driver placed in its packet buffers; it does not by itself prove that the converter translated the packet correctly or that the TV accepted it. The TV's HDR10+ indicator is useful end-to-end confirmation.

The order in which the driver writes MSA, GMP, AVI, and VSC is an implementation detail. It is not necessarily the order the packets appear on the cable. The hardware retransmits enabled packet data as required until it is updated or disabled.

## MSA color selection

The MSA is the DisplayPort Main Stream Attribute data. One field can tell a receiver to take colorimetry from the VSC SDP. In the current patch, display version 9 clears that selection when PSR is not active, including for the HDR10+ route. This corrects the earlier probe-only behavior described in older notes. It is a code-level change; this review did not build or test it.
