## SSH Usage

1. Create key's
```
mkdir ~/.tpm2 && cd ~/.tpm2
tpm2_createprimary -A e -g 0x000b -G 0x0001 -C po.ctx
tpm2_create -c po.ctx -g 0x000b -G 0x0001 -o key.pub -O key.priv
tpm2_load -c po.ctx -u key.pub -r key.priv -n key.name -C obj.ctx
tpm2_evictcontrol -A o -c obj.ctx -S 0x81010010
rm key.name *.ctx
```
2. Create configuration file and change it for your setup
```
cp config.sample ~/.tpm2/config
```
3. Extract public key
```
ssh-keygen -D libtpm2-pk11.so
```
4. Use your TPM key
```
ssh -I libtpm2-pk11.so ssh.example.com
```
or add the PKCS#11 module to your ssh config in `~/.ssh/config`:
```
Host *
    PKCS11Provider libtpm2-pk11.so
```