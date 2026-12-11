[![Build Status](https://github.com/herumi/bls-go-binary/actions/workflows/main.yml/badge.svg)](https://github.com/herumi/bls-go-binary/actions/workflows/main.yml)

# bls with compiled static library

This repository contains compiled static library of https://github.com/herumi/bls without `BLS_ETH=1`.
See [releases](https://github.com/herumi/bls-go-binary/releases/).

If you want the binary compatible with eth2-spec, then see [bls-eth-go-binary](https://github.com/herumi/bls-eth-go-binary).

* SecretKey; Fr
* PublicKey; G2
* Signature; G1

# News
- 2023/Aug/17 The performance of Sign is a little improved.

# How to run `examples/sample.go`

```
git clone -b release https://github.com/herumi/bls-go-binary
cd bls-go-binary
go run examples/agg-verify.go
```

# How to use `setup_vendor.sh`
Since this package includes C headers and libraries,
when using `go build -mod=vendor`, please run:

```bash
$GOMODCACHE/github.com/herumi/bls-go-binary@<version>/setup_vendor.sh
```

# How to build the static binary
The following steps are not necessary if you use release branch.

```
git clone https://github.com/herumi/bls-go-binary
cd bls-go-binary
git submodule update --init --recursive
go test ./bls
```

## Linux, Mac, Windows(mingw64)
On x64 Linux,
```
make
```

Otherwise, clang is necessary to build ll files.
```
make CXX=clang++
```

### Cross compile on macOS

```
make ARCH=x86_64 # for Intel mac
make ARCH=arm64  # for M1 mac
```

### Cross compile of aarch64 on x64 Linux

```
sudo apt-get install gcc-multilib
make -C src/bls -f Makefile.onelib build_aarch64 CXX=clang++ -j OUT_DIR=../..
```

# Android
```
make android
```

If you need a shared library, then after `make clean`,

```
make android BLS_LIB_SHARED=1
```

# iOS
```
make ios
```

# how to release (internal notification)
Run the `Release` workflow on master with a version `vX.Y.Z`.
It builds the libraries, merges master into the release branch, commits the libraries and makes the tag.
```
gh workflow run release.yml -f version=vX.Y.Z
```
The libraries for all platforms are also built on every push (`build.yml`), so try changes on the dev branch before merging them into master.

# Author

MITSUNARI Shigeo(herumi@nifty.com)

# Sponsors welcome
[GitHub Sponsor](https://github.com/sponsors/herumi)
