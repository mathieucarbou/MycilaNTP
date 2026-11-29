# MycilaNTP

[![Latest Release](https://img.shields.io/github/release/mathieucarbou/MycilaNTP.svg)](https://GitHub.com/mathieucarbou/MycilaNTP/releases/)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/mathieucarbou/library/MycilaNTP.svg)](https://registry.platformio.org/libraries/mathieucarbou/MycilaNTP)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](code_of_conduct.md)

[![Build](https://github.com/mathieucarbou/MycilaNTP/actions/workflows/ci.yml/badge.svg)](https://github.com/mathieucarbou/MycilaNTP/actions/workflows/ci.yml)
[![GitHub latest commit](https://badgen.net/github/last-commit/mathieucarbou/MycilaNTP)](https://GitHub.com/mathieucarbou/MycilaNTP/commit/)
[![Build with Ona](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/mathieucarbou/MycilaNTP)

A simple and efficient NTP library for ESP32 / Arduino

## Releasing

Run the **Bump version** workflow with a `major.minor.patch` version to open a pull request against the default branch. The script can also be run locally as `python3 .github/scripts/update-version.py 1.2.3`; it updates the library descriptors, version macros, and current-version references in the README and documentation.

The workflow requires Actions to be allowed to create pull requests in the repository settings. Pull requests created with `GITHUB_TOKEN` do not trigger other workflows; optionally configure a `VERSION_BUMP_TOKEN` repository secret with a token that can write contents and pull requests to run the usual checks.

After merging the bump, create and push a tag for that commit. Run **Publish to PlatformIO** with the tag name (or `latest` for the most recently created tag). Configure the `PLATFORMIO_AUTH_TOKEN` repository secret before publishing.

## Basic Usage

Setup:

```c++
Mycila::NTP.setTimeZone("Europe/Paris");
Mycila::NTP.sync("pool.ntp.org");
```

Then query state:

```c++
Mycila::NTP.isSynced();
Mycila::NTP.getTimezoneInfo();
```

A=It is also possible to manually sync the time:

```c++
const timeval tv = {sec, millis};
Mycila::NTP.sync(tv);
```
