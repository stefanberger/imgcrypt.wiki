The following example shows how to encrypt and decrypt a container image using an RSA key provided by a Pkcs11 device. We use softhsm2 as an example Pkcs11 device since it is commonly available. The `certtool` we are using is part of the gnutls package.

## Setting up SoftHSM2

First we install softhsm2 and gnutls and setup softhsm2:

```
  #> sudo apt-get install -y softhsm gnutls-bin p11-kit     # Debian/Ubuntu
  #> sudo dnf install -y softhsm gnutls-utils p11-kit       # Fedora/RedHat

  #> mkdir -p ~/.config/softhsm2/tokens

  #> cat <<_EOF_ > ~/.config/softhsm2/softhsm2.conf
directories.tokendir = ${HOME}/.config/softhsm2/tokens
objectstore.backend = file
log.level = DEBUG
slots.removable = false
_EOF_

  #> export SOFTHSM2_CONF=${HOME}/.config/softhsm2/softhsm2.conf

  #> softhsm2-util --init-token --label mytoken --free --so-pin my-so-pin --pin my-pin
Slot 0 has a free/uninitialized token.
The token has been initialized and is reassigned to slot 353319736
```

## Creating an RSA key

Now we use certtool to create the private RSA key pair for encrypting and decrypting the image.

In every step involving Pkcs11 URIs one has to use the Pkcs11 URIs shown in the local output. So, do not just copy all the command lines here. All URIs used on the command line have to be surrounded by single quotes (').

```
  #> p11tool --list-tokens
[...]
Token 2:
	URL: pkcs11:model=SoftHSM%20v2;manufacturer=SoftHSM%20project;serial=de23c1530413885f;token=mytoken
	Label: mytoken
	Type: Generic token
	Flags: RNG, Requires login
	Manufacturer: SoftHSM project
	Model: SoftHSM v2
	Serial: de23c1530413885f
	Module: /usr/lib64/pkcs11/libsofthsm2.so
[...]

  #> p11tool --generate-privkey=rsa --login --set-pin my-pin --label imagekey \
'pkcs11:model=SoftHSM%20v2;manufacturer=SoftHSM%20project;serial=de23c1530413885f;token=mytoken'

[...]
lvKlyUNxxSIppuDN1d16zBma8ygztxH0N9MpifOemcvRlavDepXj6PsHq3fs17K+
+xx1GEqJVNp/C7lxH2Le0rJKrgcwLGPoDEIkMs3LMDSleI0K0Jf1jhsn63AzKWVr
+wXjDi2b1mHy2Vf84Cp+VBNARUg6dely8Bb0Hl8XKx0rAgMBAAE=
-----END PUBLIC KEY-----

  #> GNUTLS_PIN=my-pin p11tool --list-privkeys --login \
'pkcs11:model=SoftHSM%20v2;manufacturer=SoftHSM%20project;serial=de23c1530413885f;token=mytoken'

Object 0:
	URL: pkcs11:model=SoftHSM%20v2;manufacturer=SoftHSM%20project;serial=de23c1530413885f;token=mytoken;id=%2C%F1%96%77%E8%EE%26%2B%AF%43%99%F5%40%E6%47%EA%EF%56%32%03;object=imagekey;type=private
	Type: Private key (RSA-3072)
	Label: imagekey
	Flags: CKA_WRAP/UNWRAP; CKA_PRIVATE; CKA_NEVER_EXTRACTABLE; CKA_SENSITIVE; 
	ID: 2c:f1:96:77:e8:ee:26:2b:af:43:99:f5:40:e6:47:ea:ef:56:32:03

```

## Creating the Pkcs11 key file

The above output shows the Pkcs11 URI of the public and private key we just generated. We now create a key file `imagekey.yaml` that can serve as the public and private key. The important components of the URI are as follows:

* `token`: This is the name (label) of the token
* `id`: This is the ID of the object; either this or `object` need to be given and both are necessary if either one does not uniquely identify the RSA key
* `object`: This is the name (label) of the RSA key

You may construct the Pkcs11 URI only from these parameters. You will have to PCT-encode the id.

We append the following to the Pkcs11 URI:

* `module-name=softhsm2`: This is the Pkcs11 module used by softhsm2. The actual file on Fedora for example is `/usr/lib64/pkcs11/libsofthsm2.so`. The module-name describes a file that may have a prefix, in this case `lib`, and a suffix, which in this case is `.so`.
* `pin-value=my-pin`: This is the PIN (password) for using the private key. The PIN may not be necessary for using the public key, but for being able to use the key file for public _and_ private key operations we simply add the pin-value to it.

```
  #> IMAGEKEY='pkcs11:model=SoftHSM%20v2;manufacturer=SoftHSM%20project;serial=de23c1530413885f;token=mytoken;id=%2C%F1%96%77%E8%EE%26%2B%AF%43%99%F5%40%E6%47%EA%EF%56%32%03;object=imagekey;type=private'

  #> cat <<_EOF_ > ~/imagekey.yaml
pkcs11:
  uri: ${IMAGEKEY}?module-name=softhsm2&pin-value=my-pin
module:
  env:
    SOFTHSM2_CONF: ${HOME}/.config/softhsm2/softhsm2.conf
_EOF_
```

## Creating the ocicrypt.conf configuration file

We now also create a configuration file for `ocicrypt` to use and find the Pkcs11 modules on the system.

```
  #> cat <<_EOF_ > ${HOME}/.config/ocicrypt.conf
pkcs11:
  module-directories:
  - /usr/lib64/pkcs11/   # Fedora,RedHat,openSUSE
  - /usr/lib/softhsm/    # Ubuntu,Debian,Alpine
  allowed-module-paths:
  - /usr/lib64/pkcs11/
  - /usr/lib/softhsm/
_EOF_

  #> export OCICRYPT_CONFIG=${HOME}/.config/ocicrypt.conf
```

Note: As an alternative you can also use the built-in configuration by using `export OCICRYPT_CONFIG=internal`.

## Encrypting and decrypting a container image

Now we can encrypt and then decrypt a container image. The keyfile `~/imagekey.yaml` serves us as the public and private key.

```
  #> ./bin/ctr-enc images pull --all-platforms docker.io/library/bash:latest
[...]

  #> ./bin/ctr-enc images encrypt --recipient pkcs11:~/imagekey.yaml docker.io/library/bash:latest bash.enc:latest
Encrypting docker.io/library/bash:latest to bash.enc:latest

  #> ./bin/ctr-enc images layerinfo bash.enc:latest
   #                                                                    DIGEST         PLATFORM      SIZE   ENCRYPTION   RECIPIENTS
   0   sha256:e5a138fad7afa529afc5de76078a627457ed08e51f78a678a1942fc889be9a12      linux/amd64   2797541       pkcs11     [pkcs11]
   1   sha256:cdf8186cf084c398a9e0539e2e05eb0a82f93b0929d7a74a597ba2922c121edb      linux/amd64   3139434       pkcs11     [pkcs11]
   2   sha256:7308928d167f6ce7a0177eb0959df51ab876a0ad280ba88d8f951e18cfc071d3      linux/amd64       341       pkcs11     [pkcs11]
[...]
   0   sha256:f42355eabf644a497a3fb71f1e11749c63f0b86d0812a1b1ea9b4f047e736825      linux/s390x   2566189       pkcs11     [pkcs11]
   1   sha256:e098b0f5493f064a7307ae8781b71745bd5a321448e5669d919fd9d1abb5f128      linux/s390x   3141896       pkcs11     [pkcs11]
   2   sha256:9d949c771bc4af530fd0a39921f34e083c9e5681e966a400fcbb3e35d2ad1eb2      linux/s390x       337       pkcs11     [pkcs11]

  #> ./bin/ctr-enc images decrypt --key ~/imagekey.yaml bash.enc:latest bash.dec:latest
Decrypting bash.enc:latest to bash.dec:latest

  #> ./bin/ctr-enc images layerinfo bash.dec:latest
./bin/ctr-enc images layerinfo bash.dec:latest
   #                                                                    DIGEST         PLATFORM      SIZE   ENCRYPTION   RECIPIENTS
   0   sha256:df20fa9351a15782c64e6dddb2d4a6f50bf6d3688060a34c4014b0d9a752eb4c      linux/amd64   2797541                          
   1   sha256:b89aa7cc56cc1de31bb3d488b0b63b5d77f408c6b95ea66ceea3d06248b918a9      linux/amd64   3139434                          
   2   sha256:344bb7aec2e60df561b4203133096bd715c0d152971d822eccde61ab791d7d0b      linux/amd64       341                          
[...]
   0   sha256:8fb3d41b2e9a59630b51745f257cd2561f96bcd15cf309fcc20120d5fcee8c5b      linux/s390x   2566189                          
   1   sha256:8a5e2bc6040b9880b515f846a54af0b12e72c0e274d039b793f7bc2436056030      linux/s390x   3141896                          
   2   sha256:0f0046db704fba730e39d27cdac89522b7d7755430691df853184e28f9995cf4      linux/s390x       337

```

## Using a PEM formatted key for encryption

If we want another party to encrypt an image for our Pkcs11 RSA key, we would give them the PEM formatted public key. To get the public key in PEM format we can run the following command:

```
  #> GNUTLS_PIN=my-pin p11tool --login --export-pubkey --outfile imagekey.pem ${IMAGEKEY}
```

The other party would then use the following command to encrypt the image they want to share with us.

```
  #> ./bin/ctr-enc images encrypt --recipient pkcs11:~/imagekey.pem docker.io/library/bash:latest bash.enc:latest
```
