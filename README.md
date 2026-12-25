# SM8250 media

Qualcomm's code for hardware video on phones with a Snapdragon 865 or 870, with one fix. We use it for the POCO F3 (alioth). It connects Android to the video core, so that playback and recording do not run on the CPU.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates)

## What is different here

Some frames have to be converted to another color format before they are encoded. The graphics chip does that through a small library, `libc2dcolorconvert`. Our commit fixes it:

- **Colors follow the source.** If a video changes between full and limited color range, or its memory layout changes, the converter is set up again. Before, it could keep the old setup, and dark and bright areas could come out wrong.
- **Memory is always given back.** After a failed conversion, the frames stayed reserved in the graphics chip. Now they are released, and only after the chip has finished with them.
- **Clean shutdown.** The converter frees its memory in the way it was reserved.

Most videos never reach these cases. You would notice them as wrong contrast in some recordings, or as growing memory use after repeated errors.

## Use it

Evolution X already has a checkout at this path. Switch it to our branch after syncing:

```sh
cd hardware/qcom-caf/sm8250/media
git fetch https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_media aosp-17
git checkout FETCH_HEAD
```

Full steps: [organization page](https://github.com/PocoF3Releases).

## Layout

| Folder | What it holds |
| --- | --- |
| `mm-video-v4l2/` | Video decoder and encoder (`libOmxVdec`, `libOmxVenc`) |
| `mm-core/` | The list of codecs and how they are loaded |
| `libc2dcolorconvert/` | Color conversion on the graphics chip |
| `libstagefrighthw/` | Connection to Android's media service |

## Credits

Based on [LineageOS/android_hardware_qcom_media](https://github.com/LineageOS/android_hardware_qcom_media), which comes from Qualcomm and The Linux Foundation. Files are under BSD-style licenses or the Apache License 2.0; see [NOTICE](NOTICE) and the header of each file.
