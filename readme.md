# Keychron QMK Firmware
Adding More Layers to k0 max
### Option B: Build from source

Step 1:
Download qmk for windows
[https://msys.qmk.fm/]
or other [https://docs.qmk.fm/newbs_getting_started#set-up-your-environment]

Step 2:
Clone Keychron repository
```bash
git clone --recurse-submodules https://github.com/Keychron/qmk_firmware/
```
Step 3:
Test Build Environment
Open qmk mysy and type:

```bash
qmk setup Keychron/qmk_firmware
qmk compile -kb keychron/k0_max -km keychron
```
Step 4:
Add new keymap and name it
```bash
qmk config user.keyboard=k0_max -km keychron
qmk new-keymap 
```

/* Adding 2 layers to VIA */
#define DYNAMIC_KEYMAP_LAYER_COUNT 6



See the [QMK build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and [make guide](https://docs.qmk.fm/#/getting_started_make_guide) for details. New to QMK? Start with the [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## License

This project is licensed under the [GNU General Public License v2.0](LICENSE).

This repository tracks the [upstream QMK firmware](https://github.com/qmk/qmk_firmware) with Keychron-specific board definitions and firmware additions.
