Bitbake calaos-image

     Build Configuration:
     BB_VERSION        = "1.20.0"
     BUILD_SYS         = "i686-linux"
     NATIVELSBSTRING   = "Debian-7.4"
     TARGET_SYS        = "arm-oe-linux-gnueabi"
     MACHINE           = "raspberrypi"
     DISTRO            = "calaos"
     DISTRO_VERSION    = "v1"
     TUNE_FEATURES     = "armv6 vfp"
     TARGET_FPU        = "vfp"

* [Calaos OS build scripts and tools](https://github.com/calaos/calaos-os)

    source ./env.sh

    bitbake calaos-image

* [Calaos Home](https://github.com/calaos/calaos_base)

Others build systems
* [Build systems](http://habrahabr.ru/post/172349/)