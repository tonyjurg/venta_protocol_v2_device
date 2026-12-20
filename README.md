[![Project Status: Active – The project has reached a stable, usable state and is being actively developed.](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/#active) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT) [![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)  [![PyPI Version](https://img.shields.io/pypi/v/venta-protocol-v2-device)](https://pypi.org/project/venta-protocol-v2-device/) [![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/tonyjurg/venta_protocol_v2_device)

[![Tests on main](https://img.shields.io/github/actions/workflow/status/tonyjurg/venta_protocol_v2_device/tests.yml?branch=main&label=tests&logo=github)](https://github.com/tonyjurg/venta_protocol_v2_device/actions/workflows/tests.yml?query=branch%3Amain) [![CodeQL on main](https://img.shields.io/github/actions/workflow/status/tonyjurg/venta_protocol_v2_device/codeql.yml?branch=main&label=CodeQL&logo=github)](https://github.com/tonyjurg/venta_protocol_v2_device/actions/workflows/codeql.yml?query=branch%3Amain) [![Pages deployment on main](https://img.shields.io/github/actions/workflow/status/tonyjurg/venta_protocol_v2_device/deploy-pages.yml?branch=main&label=pages&logo=github)](https://github.com/tonyjurg/venta_protocol_v2_device/actions/workflows/deploy-pages.yml?query=branch%3Amain)

# venta_protocol_v2_device

Small Python library to control Venta Air Humidifiers and Washers that use Protocol Version 2 (i.e., the ones using the `/datastructure` endpoint).

## Documentation

Read the [Venta Protocol V2 documentation website](https://tonyjurg.github.io/venta_protocol_v2_device/) for setup instructions, usage guides, architecture notes, and examples. The [Python API reference](https://tonyjurg.github.io/venta_protocol_v2_device/api/) documents the current development branch and published releases.

This package intentionally mirrors the public API style of
[`venta_protocol_v3_device`](https://github.com/bobiboy/venta_protocol_v3_device)
so migration/addaptation effort is kept at a minimum.

## Example usage (local; without `pip install`)

```python
import sys
sys.path.insert(0, "../")    # relative to notebook dir
import venta_protocol_v2_device
```

## Example usage (using `pip install`)

```python
!pip install venta_protocol_v2_device
from venta_protocol_v2_device import Venta_Protocol_v2_Device

d = Venta_Protocol_v2_Device("192.168.178.87")
print(d.getStatus())
print(d.toJSON())
```

## Notebook examples

For longer, guided examples in Jupyter notebooks, see [`usage/basic_device_control.ipynb`](usage/basic_device_control.ipynb):

- Basic single-device control workflow.

## Supported control methods

- `setPower(bool)`
- `setSleepMode(bool)`
- `setAutomatic(bool)`
- `setFanSpeed(int)`
- `setTargetHum(int)`
- `setLEDStripActive(bool)`
- `setLEDStripMode(int)`
- `setLEDStripColor(str)`
- `setPowerMode(str)`
- `runUpdate(str)`

## Discovery

Based on analyzing sniffed UDP packets, it looks like discovery as found in protocol version `3.0` is not supported for protocol version `2.0` devices. Hence it is not included in this package. Instead use the device IP address directly:

```python
from venta_protocol_v2_device import Venta_Protocol_v2_Device

d = Venta_Protocol_v2_Device("192.168.178.87")
```

If you need stable addressing, configure a DHCP reservation for the Venta device in your router or access point.

## Build the documentation locally

The website uses Jekyll and the API reference uses Sphinx. Documentation tools are separate from the package's runtime dependencies. Use Python 3.12 or newer for the full versioned API build, plus Ruby with Jekyll and the `jekyll-seo-tag` plugin.

Install the tools:

```bash
gem install jekyll jekyll-seo-tag
python -m pip install -r requirements-docs.txt
```

From the repository root, build the website and the current API reference:

```bash
jekyll build --source docs --destination _site
python scripts/build_api_docs.py --output _site/api --current-only
python scripts/validate_docs.py --site _site
```

To include historical published releases, fetch the tags and run the versioned API builder instead. This step queries the public GitHub Releases API and needs an internet connection:

```bash
git fetch --tags
python scripts/build_api_docs.py --output _site/api
python scripts/validate_docs.py --site _site
```

The combined preview is written to `_site/`; the API reference starts at `_site/api/index.html`. GitHub Pages publishes the same site at `https://tonyjurg.github.io/venta_protocol_v2_device/`.

## Network security

Use this package only on a trusted local-area network and in a friendly environment. Venta protocol version 2 communicates over unauthenticated, unencrypted HTTP, so commands and telemetry can be observed or modified by anyone able to intercept local traffic.

- Do not expose the Venta device directly to the internet.
- Restrict device access to trusted hosts, preferably on an isolated home-automation network or VLAN.
- Pass only a private IPv4 address that comes from trusted configuration; never accept a device address directly from an untrusted user or request.
- Treat all device responses as untrusted network data.

## Logging and privacy

Debug logging includes request payloads and complete device responses. These records can contain control actions, sensor telemetry, device identifiers, and MAC addresses. Enable debug logging only on a trusted LAN and in a friendly environment. Protect log files from unauthorized access, retain them only as long as necessary, and redact sensitive values before sharing logs publicly.

## AI assistance disclosure

OpenAI Codex contributed to this project by reviewing the implementation and proposing, implementing, and validating security fixes and code optimizations. This work included hardening device-response processing, restricting connections to trusted LAN addresses, strengthening dependency and CI security, bounding response sizes, and improving security documentation. All Codex-assisted changes were reviewed and regression-tested on a local Venta device by the maintainer before integration.

## Corrections and/or Additions

Please feel free to raise issues or create pull request for corrections and/or additions.
