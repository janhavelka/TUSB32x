# CI source and tool pins

These release identities were checked on 2026-10-28. Compare against the
[workflow](../../.github/workflows/ci.yml) and [workflow guard](../../tools/check_ci.py)
when changing a pin. See [validation](../validation.md) for execution evidence.

## GitHub Actions

| Action | Verified release comment | Full commit |
| --- | --- | --- |
| [actions/checkout](https://github.com/actions/checkout/releases/tag/v7.0.1) | `# v7.0.1` | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| [actions/setup-python](https://github.com/actions/setup-python/releases/tag/v7.1.0) | `# v7.1.0` | `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` |
| [actions/upload-artifact](https://github.com/actions/upload-artifact/releases/tag/v7.0.2) | `# v7.0.2` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` |
| [actions/download-artifact](https://github.com/actions/download-artifact/releases/tag/v8.0.2) | `# v8.0.2` | `9000827ccba6bdab643e8b6fd33ac0654aef8333` |

## Host tools

| Tool | Pin/availability | Official source and qualification |
| --- | --- | --- |
| Python, Linux | 3.12.16 | [CPython release](https://www.python.org/downloads/release/python-31216/) is the 2026-10-25 security release. The [actions manifest](https://raw.githubusercontent.com/actions/python-versions/main/versions-manifest.json) includes Ubuntu 24.04 x64/arm64 under [3.12.16-40260402378](https://github.com/actions/python-versions/releases/tag/3.12.16-40260402378). It contains no Windows or macOS build for this source-only CPython release. |
| PyYAML | 6.0.3 | [Official PyPI release](https://pypi.org/project/PyYAML/6.0.3/); requires Python >=3.8. |
| CMake Python distribution | 4.0.3 | [Official distribution release](https://pypi.org/project/cmake/4.0.3/); provides CMake 4.0.3, Python >=3.7, Linux/macOS/Windows wheels. |
| Ninja Python distribution | 1.13.0 | [Official distribution release](https://pypi.org/project/ninja/1.13.0/); Python >=3.8. Executable reports the distribution's `1.13.0.gd74ef.kitware.jobserver-pipe-1` suffix. |
| GNU C++, Clang | GCC 14, Clang 18 on Ubuntu 24.04 | [Hosted image inventory](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md), image 20261023.334.3, lists GCC 14.2.0 and Clang 18.1.3. Pin executable majors and record actual compiler/apt patch versions in runtime evidence; the hosted OS package set is mutable. |
| PlatformIO | 6.1.19 retained | [Official release history](https://docs.platformio.org/en/latest/core/history.html), 2026-02-04; [tag](https://github.com/platformio/platformio-core/releases/tag/v6.1.19) resolves to `15b8859aee4731fe4c5c6b06f74972535601eeb2`. |

The declared workflow selects the official Doxygen 1.13.2 Linux binary:
[release](https://github.com/doxygen/doxygen/releases/tag/Release_1_13_2),
[asset](https://github.com/doxygen/doxygen/releases/download/Release_1_13_2/doxygen-1.13.2.linux.bin.tar.gz).
The reviewer streamed the official asset: 78,038,269 bytes, SHA-256
`f2c0a349403bc5b5ade3f501301e32b49ea31b3182666954bc398452fbc0dd1c`.
The release API supplies no digest; this hash was computed from the downloaded
bytes. Runtime compatibility of that binary was not tested by this reviewer.

## Arduino and native SDK sources

Keep the existing Arduino row pinned to [pioarduino 55.03.311](https://github.com/pioarduino/platform-espressif32/releases/tag/55.03.311),
commit `2a01b8848872983802e5f6f17d0b004df659b3c9`. Its official
[platform.json](https://raw.githubusercontent.com/pioarduino/platform-espressif32/55.03.311/platform.json)
directly names Espressif Arduino 3.3.11 core/libs assets and native IDF v5.5.5.
The manifest bytes have SHA-256
`cf752e458b9042e4b953f4dc7a0b6ddc1f9e87a02ff1f2ee67c4cfe5acc18f55`.
[Arduino 3.3.11](https://github.com/espressif/arduino-esp32/releases/tag/3.3.11)
resolves to `189089bb76e74978dc95abebefdad42b0d421ba9`; its release explicitly
uses IDF 5.5.5.

The native matrix uses 5.5.5 and 6.1 (SDK version 6.1.0) on S2 and S3.
A different SDK needs a separate review of the transport, application and
compiler settings.

| SDK | Official source commit | Docker Hub manifest index digest |
| --- | --- | --- |
| [v5.5.5](https://github.com/espressif/esp-idf/releases/tag/v5.5.5) | `b774170ff46c393eeb5e495ea37936038d3f4f4f` | `sha256:a9231d0697ab8f7517cc072e93b7c83e04907bfbfba80b6440d7dbbf90665cf2` |
| [v6.1](https://github.com/espressif/esp-idf/releases/tag/v6.1) | `fff9895c82d744c7237be8847347bdd1b07c6643` | `sha256:81893c71bb5e570088901f21def8684c25cd2a9020281bd01b843a7655edb18c` |

The official tag APIs were read directly:
[v5.5.5](https://hub.docker.com/v2/repositories/espressif/idf/tags/v5.5.5),
[v6.1](https://hub.docker.com/v2/repositories/espressif/idf/tags/v6.1).
The respective Linux amd64 child digests are
`sha256:6e2800a69f1c6521a5651da524f811e237d13e34cad369687916d0ad0bc4ef89`
and `sha256:f81b6e077e6af93c312181cd7d4e7936cfbafc5c7f77cbacba8fdd34994f218a`.
The index digests support both advertised Linux architectures; prefer the index
pin with an explicit runner architecture. These checks did not run either image.

The official `components/esp_driver_i2c/i2c_master.c` bytes were fetched afresh:

| Version/source | Bytes | SHA-256 |
| --- | --- | --- |
| [5.5.5 driver](https://github.com/espressif/esp-idf/blob/b774170ff46c393eeb5e495ea37936038d3f4f4f/components/esp_driver_i2c/i2c_master.c) | 69,303 | `884ee968512d8e375cd863641a325c4c8d98a21fa302b9cbcc5627f156dda790` |
| [6.1 driver](https://github.com/espressif/esp-idf/blob/fff9895c82d744c7237be8847347bdd1b07c6643/components/esp_driver_i2c/i2c_master.c) | 69,351 | `3ebaeee176e2ff731d15c69a7629c32c0339817afcd31e93da167f4f6b9d9ca0` |

The direct diff keeps the synchronous semaphore/command/event waits and retained
read handling, but changes non-DONE status from ESP_ERR_INVALID_STATE to
ESP_ERR_INVALID_RESPONSE. Preserve generic I2C_ERROR and full detail; the new
source comment does not prove a NACK phase. It changes clock/HAL macros, adds an
IRAM-safe receive-buffer check, and changes bus teardown/error paths. The complete
HAL/common-driver/interrupt and resource-lifetime comparison is recorded in
[the SDK audit](idf-sdk.md); real image links remain a separate gate.

See the [CI matrix](../development.md#declared-ci-matrix) for job
ownership, archive reuse and evidence retention.
