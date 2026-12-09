# wiki-transfer

Single-use transfer files for a [wiki-js-deployable](https://github.com/mirrorsedgepro-stack/wiki-js-deployable)
server, published here so that a machine that cannot sign in to GitHub can download them.

The data parts (`data.tar.gpg.part-*`) are encrypted (gpg, AES-256). They cannot be read without a passphrase that
is not stored here. The Wiki.js image parts are the public `ghcr.io/requarks/wiki` image, split for GitHub's
2 GiB file limit. `import.sh` and `survey.sh` are the repo's `tools/import-dump.sh` and `tools/survey.sh`.

The release is deleted once the transfer is done.
