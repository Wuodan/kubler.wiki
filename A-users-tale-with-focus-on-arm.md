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
I want to build images for arm on arm first, this is what I think I should to

|Task|Comment|Background task|
|---|---|---|
|1. new namespace|||
|2. new builder bob|need this or can we do it with variables?||
|3. new builder bob-musl|""||
|4. new image busybox|||
