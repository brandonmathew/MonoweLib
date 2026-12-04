# MonoweLib

Encrypted, Ed25519-signed core lib releases for the Monowe stub updater.
Each release carries manifest.json (version + SHA-256 of the plaintext lib),
manifest.sig (Ed25519 signature over the manifest), and monowe-core.bin
(AES-256-GCM encrypted core lib). The stub in the Monowe APK downloads
these from the latest release.
