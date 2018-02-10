Create a primary key with hash algorithm _sha256_ and key algorithm _rsa_ and store the object context in a file (_po.ctx_)
```
tpm2_createprimary -H o -g sha256 -G rsa -C po.ctx
```

Now create an object that can be loaded into the TPM with parent object from file (_po.ctx_) using hash algorithm _sha256_ and key algorithm _rsa_ output the public and private keys to _key.pub|priv_
```
tpm2_create -c po.ctx -g sha256 -G rsa -u key.pub -r key.priv
```

Load the private and public keys into the TPM's transient memory
```
tpm2_load -c po.ctx -u key.pub -r key.priv -C obj.ctx
```

Make the object persistent, specifying a valid handle
```
tpm2_evictcontrol -A o -c obj.ctx -H 0x81010010
```

Now you can remove all temporarily files.
```
rm key.name *.ctx
```