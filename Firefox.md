TPM2-PK11 can be used to protect private keys of client certificates in Firefox. Therefore you first need to [create a certificate](https://github.com/irtimmer/tpm2-pk11/wiki/Create-certificate) which is signed/trusted by the server to which you want authenticate using the certificate.

## Setup

1. Go to _Preferences / Privacy & Security_ and click on the button _Security Devices_
2. Press _Load_ and select the _libtpm2-pk11.so_ installed on your system
3. After loading the _TPM2 PKCS11 Slot_ should now be listed in the _Device Manager_ and your certificates should be listed when selecting _View Certificates_ under _Your Certificates_
