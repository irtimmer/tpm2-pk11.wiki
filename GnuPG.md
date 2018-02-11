## Setup
1. Install [gnupg-pkcs11-scd](https://github.com/alonbl/gnupg-pkcs11-scd) as its required to be able to use PKCS #11 modules as smard-card in GnuPG
2. Set _scdaemon-program_ in _~/.gnupg/gpg-agent.conf_ to point to _gnupg-pkcs11-scd_
```
scdaemon-program /usr/bin/gnupg-pkcs11-scd
```
3. Configure _gnupg-pkcs11-scd_ by editing _~/.gnupg/gnupg-pkcs11-scd.conf_ to let is use TPM2-PK11
```
providers tpm
provider-tpm-library /usr/lib/libtpm2-pk11.so
```
4. Ensure you have [created a (self signed) certificate](https://github.com/irtimmer/tpm2-pk11/wiki/Create-certificate) for your private key as _gnupg-pkcs11-scd_ uses the certificate for reading the public key.
5. Refresh local key store of GPG by running and connect to the gpg agent
```
gpg --card-status
gpg-agent --server gpg-connect-agent
```
6. Enter _"SCD LEARN"_ and look for _"KEY-FRIEDNLY"_ responses, the first field is the keygrip, the second
is the subject name of the certificate.
7. Create a new GPG key by running
```
gpg --expert --full-generate-key
```
or add a subkey to an existing GPG key by running
```
gpg --expert --edit-key KEY_ID
gpg> addkey
```
8. Select option _(13) Existing key_ and enter the keygrip of the TPM key you want to use