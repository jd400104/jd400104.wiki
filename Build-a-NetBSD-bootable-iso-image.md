
To build an ISO Image with source, run the following commands as `root` in `/usr/src`:

```
 ./build.sh  -j8 -O ~/obj  tools && \
 ./build.sh  -j8 -O ~/obj  release && \
 ./build.sh  -j8 -O ~/obj  kernels && \
 ./build.sh  -j8 -O ~/obj  sets && \
 ./build.sh  -j8 -O ~/obj  sourcesets && \
 ./build.sh  -j8 -O ~/obj  iso-image-source && \
  date
```

Even it works for non-root users.

```
 ./build.sh  -U -u -j8 -O ~/obj  tools && \
 ./build.sh  -U -u -j8 -O ~/obj  release && \
 ./build.sh  -U -u -j8 -O ~/obj  kernels && \
 ./build.sh  -U -u -j8 -O ~/obj  sets && \
 ./build.sh  -U -u -j8 -O ~/obj  sourcesets && \
 ./build.sh  -U -u -j8 -O ~/obj  iso-image-source && \
  date
```
Which is based on [chapter 33](http://www.netbsd.org/docs/guide/en/chap-build.html)

It works in vm installed from [NetBSD 10 BETA iso images](http://nycdn.netbsd.org/pub/NetBSD-daily/netbsd-10/latest/images/) which is probably based on [this commit](https://github.com/NetBSD/src/tree/b301223dc42c877e14b74390d73e37c9cc49e4c5). But in [NetBSD-Current](http://nycdn.netbsd.org/pub/NetBSD-daily/HEAD/latest/images/),
 there might be some errors like:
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

Another issue for NetBSD-current is that libssl.so.14 could not be found which is the similar issue like [this](https://mail-index.netbsd.org/pkgsrc-users/2020/02/21/msg030505.html). The current has got libssl.so15 yet the packages are still on libssl.so.14.


A post on how to [install neovim](https://unixism.net/2020/07/installing-neovim-on-netbsd/) have a solution.


[An interesting post about NetBSD in 2022](https://www.theregister.com/AMP/2022/08/10/netbsd_93/)