# wiki-transfer

An encrypted copy of a Wiki.js wiki, for a server installed with
[wiki-js-deployable](https://github.com/mirrorsedgepro-stack/wiki-js-deployable). The data files in the release
are encrypted (gpg, AES-256). The passphrase is not stored here and travels separately; without it they are
unreadable. The copy holds no passwords, keys or tokens of the wiki it came from.

Current release: **update-20261229** (Wiki.js 3.12.0, Ubuntu 24.04 amd64).

## Importing it

On the server, in a folder with 14 GB free (your home folder, not `/opt/wikijs`, which needs 5 GB of its own
for the backup):

    mkdir -p ~/wiki-transfer-20261229 && cd ~/wiki-transfer-20261229
    base=https://github.com/mirrorsedgepro-stack/wiki-transfer/releases/download/update-20261229
    for f in SHA256SUMS data.tar.gpg.part-00 data.tar.gpg.part-01 data.tar.gpg.part-02 import.sh README.txt survey.sh wiki-3.12.0-amd64.tar.part-00 wiki-3.12.0-amd64.tar.part-01 ; do
      curl -fL --retry 5 -C - -O "$base/$f"
    done
    sha256sum -c SHA256SUMS
    sudo bash import.sh NAME

`NAME` is the DNS name people use for the wiki on that network. The import asks for the passphrase, backs the
wiki up to `/opt/wikijs/backup-before-import-<time>.dump`, replaces it with the copy, and prints how to roll
back. The wiki is down for about 15 to 20 minutes. It keeps:

- the passwords of everyone who already has an account on the server (accounts switched off there stay off);
- the server's own accounts, front page and sign-in redirects;
- the server's own signing keys.

People who are new in this copy get a first password in `/opt/wikijs/LOGINS.txt` (`sudo cat` it, hand them
out, delete the file). When the import says `Done.`, delete the download folder.

If the server cannot reach GitHub, download the same files on a machine that can, copy the folder across
(`scp -r`), and run the last two commands there.

## Checksums

If `SHA256SUMS` will not download, paste this into a file of that name next to the others:

```
772dc82e8e5e4624a72cff943bd358d5b057e73b87042d27c8ded1800919e37e  README.txt
e3c5d8c0e5c5a0de12ac2e436da74a22322c3533b42bb5bca347d7f9eab85a47  data.tar.gpg.part-00
3c6fcac7e615fdb6d252423cfd95153b80817e47f56c87083dee674952664178  data.tar.gpg.part-01
98a7dfed5970312e4b55a19ab577bccb3aef87ae6028a4250917ffe4c0d81c23  data.tar.gpg.part-02
356ed9ac67fcbce86c00c03ae415d71e4493abb43ebca3f2f37cc18123fe37f2  import.sh
d91ef9c51044ebcea80b8c678a5c352dd501f3f013aac68e0c7d45b0a79f7f46  survey.sh
b99d4578f0863dac0519a8f966c20374eb50b0ea8adf066ac52334081d2a1a52  wiki-3.12.0-amd64.tar.part-00
f90eb38abac391fff7445e4bf02d503675f56c050b002e75e58e3967f9caee04  wiki-3.12.0-amd64.tar.part-01
```
