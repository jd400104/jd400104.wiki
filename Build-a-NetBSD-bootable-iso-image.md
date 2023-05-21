
To build an ISO Image with source, run the following commands:

```
 ./build.sh  -j8 -O ~/obj  tools && \
 ./build.sh  -j8 -O ~/obj  release && \
 ./build.sh  -j8 -O ~/obj  kernels && \
 ./build.sh  -j8 -O ~/obj  sets && \
 ./build.sh  -j8 -O ~/obj  sourcesets && \
 ./build.sh  -j8 -O ~/obj  iso-image-source && \
  date
```

There might be some errors like:
```
--- includes-crypto/external ---
/usr/src/crypto/external/bsd/openssl/lib/libcrypto/gen /usr/src/crypto/external/bsd/openssl/dist/include/openssl/asn1.h.in > asn1.h
sh: /usr/src/crypto/external/bsd/openssl/lib/libcrypto/gen: no execute permission
*** Failed target: asn1.h

```

To resolve the issue:

```
chmod 764 /usr/src/crypto/external/bsd/openssl/lib/libcrypto/gen
```


It is necessary to run the second command ```  ./build.sh  -j8 -O ~/obj  kernels ``` otherwise the system installed by boot from the iso will not have a kernel.

The host is a NetBSD-current installed from [NetBSD-Current iso images](http://nycdn.netbsd.org/pub/NetBSD-daily/HEAD/latest/images/). 

[neovim with lib](https://unixism.net/2020/07/installing-neovim-on-netbsd/)