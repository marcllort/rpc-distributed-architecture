# RPC in Distributed Systems

A C exercise implementing remote procedure calls, including client, server, and XDR/RPC interface files.

## Repository map

- [`Makefile.xat`](Makefile.xat)
- [`xat.h`](xat.h)
- [`xat.txt`](xat.txt)
- [`xat.x`](xat.x)
- [`xat_client.c`](xat_client.c)
- [`xat_clnt.c`](xat_clnt.c)
- [`xat_server.c`](xat_server.c)
- [`xat_svc.c`](xat_svc.c)

## Build

The supplied [Makefile.xat](Makefile.xat) expects a C compiler and a classic ONC RPC toolchain with `rpcgen` and `libnsl`.

```sh
make -f Makefile.xat
```

The Makefile builds `xat_server` and `xat_client`. The client accepts a server host and a username. The build plan was checked with `make -n -f Makefile.xat`; linking and runtime behaviour have not been verified on modern RPC installations.
