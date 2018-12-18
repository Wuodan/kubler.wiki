# My goals

* fun
* improve knowledge of Docker, Gentoo and toolchains
* build docker images on arm for arm (armv6hf, armv7a, arm64)
* build docker images on amd64 for arm (crossdev)

# Resources
* [Example armv7a setupi from 2016](https://github.com/edannenberg/kubler/commit/4f292760bfe337dba47915273ed860a2134da9e9)
* [Issue #43: edannenberg explains a couple things](https://github.com/edannenberg/kubler/issues/43)


# Questions

1. main README.md: "Essentially enables [nested](https://github.com/docker/docker/issues/7115) docker builds"

The referenced docker-issue is closed and Docker now supports [multi-stage-builds](https://docs.docker.com/develop/develop-images/multistage-build/). Is this the same as nested builds?


# Plan

I want to build images for arm on arm first, this is what I think I should to according to [#43 answer to question 10](https://github.com/edannenberg/kubler/issues/43):

> bob-musl is used to create the gentoo-bb/busybox image. Then gentoobb/glibc, which uses FROM gentoobb/busybox, is built, but instead of using the parent bob-musl-busybox build container we switch to the default bob build container.


## Tasks


### New namespace: wuodan-arm
**Config:** 

* DEFAULT_BUILDER="wuodan-arm/bob"
* BOB_MAKEOPTS=-j5 (for building on rpi3b+)


### New builder: wuodan-arm/bob-musl
Need this or can we use kubler-namespace and configure it with variables?

**Config:** build.conf

* BOB_CHOST='armv7a-hardfp-musl'
* BOB_CFLAGS="${BOB_CFLAGS:--O2 -march=armv7-a -mfpu=neon-vfpv4 -mfloat-abi=hard}"

**Build:** build.sh

* `configure_bob()`: stage3 builder setup(?)
* set keywords '+~arm' instead of '+~amd64'

**Dockerfile.template:**

* FROM ${NAMESPACE}/bob-musl (no change)


### New image: wuodan-arm/busybox

Need this or can we use kubler-namespace and configure it with variables?

It's identical to kubler/busybox, but $NAMESPACE is different.

**Config:** build.conf

BUILDER="${NAMESPACE}/bob-musl"
