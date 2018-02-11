# TPM2-PK11

With TPM2-PK11 you can use your TPM keys in applications which support the PKCS #11 standard.
By using a TPM your private keys are better protected against theft.

## Usage

1. First step is to create a TPM key, see also [Create TPM key](https://github.com/irtimmer/tpm2-pk11/wiki/Create-TPM-key)
2. Install TPM2-PK11 and copy _config.sample_ to _~/.tpm2/config_
3. Create a certificate if necessary, see also [https://github.com/irtimmer/tpm2-pk11/wiki/Create-certificate](https://github.com/irtimmer/tpm2-pk11/wiki/Create-certificate) 
4. Configure your application to use TPM2-PK11 and the created TPM key
  * For OpenSSH Client see [OpenSSH Client](https://github.com/irtimmer/tpm2-pk11/wiki/OpenSSH-Client)
  * For Firefox see [Firefox](https://github.com/irtimmer/tpm2-pk11/wiki/Firefox)
  * For GnuPG see [GnuPG](https://github.com/irtimmer/tpm2-pk11/wiki/GnuPG)
