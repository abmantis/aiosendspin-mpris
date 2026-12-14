# aiosendspin-mpris

MPRIS integration for [aiosendspin](https://github.com/Sendspin/aiosendspin) applications.

This package provides MPRIS (Media Player Remote Interfacing Specification) support, allowing desktop environments on Linux to display playback information and control Sendspin playback through standard media controls.

## Installation

```bash
pip install aiosendspin-mpris
```

The library depends on aiosendspin-mpris when installing on Linux. Without it (on other operating systems), the library gracefully degrades: MPRIS features are disabled, and methods like `set_metadata()`, `set_playback_state()`, etc. become no-ops that log warnings.



## Album art

When the `SendspinClient` has the `ARTWORK` role, the image on artwork channel 0 is exposed to MPRIS
clients as `mpris:artUrl`. MPRIS only supports artwork by URL, so each image is written to a private
temporary directory (under `$XDG_RUNTIME_DIR` when set) and removed again on `stop()`. Applications
that get artwork another way can call `set_artwork(image_bytes)` themselves.

## License

Apache-2.0
