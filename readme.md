# Keychron QMK Firmware

### Option B: Build from source

Set up your build environment and compile custom firmware:

```bash
python3 -m pip install qmk
qmk setup Keychron/qmk_firmware
qmk compile -kb keychron/k0_max -km keychron
qmk flash -kb keychron/k0_max -km keychron
```

See the [QMK build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and [make guide](https://docs.qmk.fm/#/getting_started_make_guide) for details. New to QMK? Start with the [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## License

This project is licensed under the [GNU General Public License v2.0](LICENSE).

This repository tracks the [upstream QMK firmware](https://github.com/qmk/qmk_firmware) with Keychron-specific board definitions and firmware additions.
