# wiki-transfer

Single-use transfer files for a [wiki-js-deployable](https://github.com/mirrorsedgepro-stack/wiki-js-deployable)
server, published here so that a machine that cannot sign in to GitHub can download them.

The data parts (`data.tar.gpg.part-*`) are encrypted (gpg, AES-256). They cannot be read without a passphrase that
is not stored here. The Wiki.js image parts are the public `ghcr.io/requarks/wiki` image, split for GitHub's
2 GiB file limit. `import.sh` and `survey.sh` are the repo's `tools/import-dump.sh` and `tools/survey.sh`.

To import on another network, give that server's DNS name and IP: `sudo bash import.sh wiki.example.net 10.0.0.5`
(the wiki-js-deployable installer must already be set up there).

The release is deleted once the transfer is done.

## If `SHA256SUMS` will not download

Make it on the server instead: copy this block (the copy button at its top right), paste it into the SSH session in
the folder that holds `import.sh`, then check that every line says `OK` before running `sudo bash import.sh`.

```
cat > SHA256SUMS <<'EOF'
5b9729de2c8416af0013a7642a5103a39206a372e5fedc0197381f7c9ae83ea2  README.txt
644f4774f0cc5a02cc4aef25f34d4ffbc91991e75b191dd6e75a57e9bf327566  data.tar.gpg.part-00
ac58fa3aaf0afeb1735bc394ab27d6e9fe61ddf12a10874ffd89f1fdcd1fa6cb  data.tar.gpg.part-01
ccc63356ff174272924f2b073e50ca4ca3635ec1277ccfaebe27996e1a0d5c85  data.tar.gpg.part-02
b28602d44a065beadf41d1d781f49f145aad38865716cb71719366ece8cf75ef  import.sh
f085e2d131d2444e1f712e0b9ec8fb6b17ab777e59d75b53f3f907bba67c6a4f  survey.sh
c4afb0dc9c70f40316b30c8f6a7fe0724aeda8f5739ba49123824f977f4f2ac9  wiki-3.8.1-amd64.tar.part-00
021ea318e6f17db6e356a26fe3662619a44ddf0448250921b8d20e9f531f840b  wiki-3.8.1-amd64.tar.part-01
EOF
sha256sum -c SHA256SUMS
```
