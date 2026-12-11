# Signing

The release APK is signed with the YourNotes release key.

| | |
|---|---|
| Alias | `yournotes` |
| Key algorithm | RSA 4096, SHA384withRSA, valid 10000 days |
| Certificate SHA-256 | `D8:EC:64:46:43:4F:2C:54:4C:55:64:6E:9C:56:36:1F:87:2D:A0:ED:FA:DA:1D:D9:19:C5:0A:0B:43:02:5E:E4` |
| Keystore file | `yournotes-release.jks`, kept outside this repository |

The keystore is not in this repo and must never be. It lives in the private Drive
folder that holds the other app keystores, and the passwords are in the vault. The CI
reads it from repository secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`,
`KEY_PASSWORD`.

Releases up to and including v1.2.1 were debug builds, not release builds, so no
previously published APK was signed with a key anyone holds. This key starts the
release line; every future release must be signed with it or it cannot be installed
over an existing one.
