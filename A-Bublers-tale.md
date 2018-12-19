> A 'Bub' in German is a boy.

At the core ~~Kubler~~ _Bubler_ is just a boy, that, well, takes things apart ... and things are not necessarly operational once he puts things back together. He really does ~~not care that much ...~~ _care a lot about the details because he wants to learn something._ So what, some ~~people~~ _boys_ just like to take things apart. Don't judge.

# Goals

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

1. Docker volumes

One way to break kubler is to delete all docker volumes at the wrong time. How and when are those docker volumes used by kubler?

The volumes have cryptic names like `15b3156f5122e8659513e9ca625db97be16713c815f1cdd30c4124e068faab94` and `docker volume inspect` is not helpful either. I would like to know how, when, and by which container each volume is used by kubler.


# Plan

I want to build images for arm on arm first, this is what I think I should to according to [#43 answer to question 10](https://github.com/edannenberg/kubler/issues/43):

> bob-musl is used to create the gentoo-bb/busybox image. Then gentoobb/glibc, which uses FROM gentoobb/busybox, is built, but instead of using the parent bob-musl-busybox build container we switch to the default bob build container.

# Trivia

## Debug settings
```
# for kubler
export NO_CLEANUP=1
export _arg_debug=on
```

## kubler/tmp
Contains:
* distfiles: like /usr/portage/distfiles
* downloads: contains:
  * portage-DATE.tar.xz
  * stage3-ARCH-DATE.tzt.bz2
* oci-registry: ??
* packages: contains:
  * armv7a-hardfp-musl
  * armv7a-unknown-linux-gnueabihf-musl

# Tasks


## New namespace: bubler-armv7a
**Config:** 

* DEFAULT_BUILDER="bubler-armv7a/bob"
* BOB_MAKEOPTS=-j5 (for building on rpi3b+)


## New builder: bubler-armv7a/bob-musl
Need this or can we use kubler-namespace and configure it with variables?

**Config:** build.conf

* BOB_CHOST='armv7a-hardfp-musl'
* BOB_CFLAGS="${BOB_CFLAGS:--O2 -march=armv7-a -mfpu=neon-vfpv4 -mfloat-abi=hard}"

**Build:** build.sh

* `configure_bob()`: stage3 builder setup(?)
* set keywords '+~arm' instead of '+~amd64'

**Dockerfile.template:**

* FROM ${NAMESPACE}/bob-musl (no change)


## New image: bubler-armv7a/busybox

Identical to kubler/busybox, but $NAMESPACE is different.


## Build bubler-armv7a/busybox

--> bootstrap kubler-gentoo/portage

Step 1/5 : FROM busybox:latest
Step 3/5 : COPY portage-20181218.tar.xz /
Step 4/5 : RUN xzcat /portage-20181218.tar.xz | tar -xf - -C /var/sync && \
               rm /portage-20181218.tar.xz
Step 5/5 : VOLUME /var/sync /var/lib/layman /var/cache/eix

> docker build -t kubler-gentoo/portage:20181218 (somewhere in lib??)

Successfully tagged kubler-gentoo/portage:20181218

--> create portage container, this may take a few moments..

> docker run --name kubler-gentoo-portage kubler-gentoo/portage true

--> import kubler-gentoo/stage3-armv7a_hardfp-musl-hardened:20180815 using stage3-armv7a_hardfp-musl-hardened-20180815.tar.bz2

> docker import - kubler-gentoo/stage3-armv7a_hardfp-musl-hardened:2018081

--> build image bubler-armv7a/bob-musl-core
--> phase 2: build bubler-armv7a/bob-musl-core:20181130
Step 1/10 : FROM kubler-gentoo/stage3-armv7a_hardfp-musl-hardened
Step 3/10 : RUN set -x && \
				echo 'GENTOO_MIRRORS="http://distfiles.gentoo.org/"' >>
/etc/portage/make.conf && \
                mkdir -p /etc/portage/repos.conf /usr/portage &&
sed -e 's|^sync-uri =.*|sync-uri = ${BOB_SYNC_URI}|'         -e 's|^sync-type
=.*|sync-type = ${BOB_SYNC_TYPE}|'     /usr/share/portage/config/repos.conf >
/etc/portage/repos.conf/gentoo.conf && \
                chown -R portage:portage
/usr/portage && \
                mkdir -p /etc/portage/profile

 ---> Running in fbedf248ef44

+ echo 'GENTOO_MIRRORS="http://distfiles.gentoo.org/"'
+ mkdir -p /etc/portage/repos.conf /usr/portage
+ sed -e 's|^sync-uri =.*|sync-uri = ${BOB_SYNC_URI}|' -e 's|^sync-type =.*|sync-type = ${BOB_SYNC_TYPE}|' /usr/share/portage/config/repos.conf
+ chown -R portage:portage /usr/portage
+ mkdir -p /etc/portage/profile

Removing intermediate container fbedf248ef44

Step 4/10 : ENV DEF_CHOST="armv7a-hardfp-musl"     DEF_CFLAGS="-O2 -march=armv7-a -mfpu=neon-vfpv4 -mfloat-abi=hard"     DEF_CXXFLAGS="-O2 -march=armv7-a -mfpu=neon-vfpv4 -mfloat-abi=hard"   DEF_BUILDER_CHOST="armv7a-hardfp-musl"     DEF_BUILDER_CFLAGS="-O2 -march=armv7-a -mfpu=neon-vfpv4 -mfloat-abi=hard"     DEF_BUILDER_CXXFLAGS="-O2 -march=armv7-a -mfpu=neon-vfpv4 -mfloat-abi=hard"     PKGDIR="/packages/armv7a-hardfp-musl"

Step 5/10 : COPY etc/ /etc/
Step 6/10 : COPY build-root.sh /usr/local/bin/kubler-build-root
Step 7/10 : COPY bashrc.sh /root/.bashrc
Step 8/10 : COPY acserver-push.sh /usr/local/bin/acserver-push
Step 9/10 : COPY portage-git-sync.sh /usr/local/bin/portage-git-sync
Step 10/10 : CMD ["/bin/bash"]

Successfully tagged bubler-armv7a/bob-musl-core:20181130

tag bubler-armv7a/bob-musl-core:latest
--> build image bubler-armv7a/bob-musl
--> phase 1: building root fs
using bubler-armv7a/bob-musl-core:20181130



switching portage profile to: /var/sync/portage/profiles/default/linux/arm/17.0/musl/armv7a/hardened

Performing Global Updates
(Could take a couple of minutes if you have a lot of binary packages.)
  .='update pass'  *='binary update'  #='/var/db update'  @='/var/db move'
  s='/var/db SLOT move'  %='binary move'  S='binary SLOT move'
  p='update /etc/portage/package.*'
/var/sync/portage/profiles/updates/1Q-2013...
/var/sync/portage/profiles/updates/2Q-2013..
....
/var/sync/portage/profiles/updates/3Q-2018...
/var/sync/portage/profiles/updates/4Q-2018...


 * Failed to change nice value to '0'
 * [Errno 1] Operation not permitted


 * IMPORTANT: 14 news items need reading for repository 'gentoo'.
 * Use eselect news read to view new items.

Calculating dependencies... done!
>>> Verifying ebuild manifests
>>> Emerging binary (1 of 5) app-shells/push-2.0-r1::gentoo
>>> Installing (1 of 5) app-shells/push-2.0-r1::gentoo
>>> Emerging binary (2 of 5) app-shells/quoter-3.0_p2-r1::gentoo
>>> Installing (2 of 5) app-shells/quoter-3.0_p2-r1::gentoo
>>> Emerging binary (3 of 5) app-portage/flaggie-0.2.1-r1::gentoo
>>> Installing (3 of 5) app-portage/flaggie-0.2.1-r1::gentoo
>>> Recording app-portage/flaggie in "world" favorites file...
>>> Emerging binary (4 of 5) app-portage/gentoolkit-0.4.2-r1::gentoo
>>> Installing (4 of 5) app-portage/gentoolkit-0.4.2-r1::gentoo
>>> Recording app-portage/gentoolkit in "world" favorites file...
>>> Emerging (5 of 5) app-portage/eix-0.33.5::gentoo

>>> Failed to emerge app-portage/eix-0.33.5, Log file:

>>> Jobs: 4 of 5 complete, 1 failed                 Load avg: 1.14, 1.46, 1.58
 * Package:    app-portage/eix-0.33.5
 * Repository: gentoo
 * Maintainer: zlogene@gentoo.org mgorny@gentoo.org,martin@mvath.de
 * USE:        arm elibc_musl kernel_linux nls userland_GNU
 * FEATURES:   preserve-libs sandbox userpriv usersandbox

./configure --prefix=/usr --build=armv7a-hardfp-musl --host=armv7a-hardfp-musl --mandir=/usr/share/man --infodir=/usr/share/info --datadir=/usr/share --sysconfdir=/etc --localstatedir=/var/lib --disable-silent-rules --docdir=/usr/share/doc/eix-0.33.5 --htmldir=/usr/share/doc/eix-0.33.5/html --libdir=/usr/lib --disable-paranoic-asserts --enable-nls --without-extra-doc --without-sqlite --without-always-accept-keywords --with-dep-default --with-required-use-default --with-portage-rootpath=/usr/armv7a-hardfloat-linux-musleabi/gcc-bin/7.3.0:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/bin --with-eprefix-default= --disable-separate-binaries --disable-separate-tools --disable-debugging --disable-new_dialect --disable-optimization --disable-strong-optimization --disable-security --disable-nopie-security --disable-strong-security
checking build system type... Invalid configuration `armv7a-hardfp-musl': system `musl' not recognized
configure: error: /bin/sh config/config.sub armv7a-hardfp-musl failed



fatal: Failed to run image bubler-armv7a/bob-musl-core:20181130
