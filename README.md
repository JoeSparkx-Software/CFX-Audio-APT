# CFX Audio APT Repository

Official signed preview packages for compatible Debian-based Linux distributions.

- [Installation, updates and removal](https://joesparkx-software.github.io/CFX-Audio-APT/)
- [CFX Audio project](https://github.com/JoeSparkx-Software/CFX-Audio)
- [Maintainer packaging guide](https://github.com/JoeSparkx-Software/CFX-Audio/blob/develop/docs/PACKAGING.md)

AMD64 packages are available; ARM64 packages are experimental and require native hardware testing. The repository uses the `preview` channel. Packages and signed metadata are generated from approved releases only. Never commit a private signing key here.

Public key fingerprint: `6968 31E2 9CEB 5954 E4B8 F614 9B48 062B 6BD9 1772`.

Alpha 5.2 is available in preview for AMD64 and experimental ARM64. Release assets are signed through the protected CI pipeline; APT repository metadata remains signed by the original primary key. The refreshed public certificate retains the primary fingerprint above and includes the release signing subkey.
