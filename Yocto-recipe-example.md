# Yocto recipe example

The following Yocto recipe can be used to build and install cote on an embedded device.

```
DESCRIPTION = "Zero-configuration microservices library in C"
AUTHOR = "Joel Guittet"
HOMEPAGE = "https://github.com/joelguittet/c-cote"
SECTION = "libs"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=69f6c60655b137621ee252a0f2cdb692"

inherit cmake pkgconfig

PR = "r0"

# Sources
SRCREV = "d2412128b48bb1b426622bd428b1ea1e792b600e"
SRC_URI = " \
    git://github.com/joelguittet/c-cote.git \
"

S = "${WORKDIR}/git"

# Configuration
do_configure_prepend() {

    # Update submodules
    cd ${WORKDIR}/git
    git submodule update --init --recursive
}

BBCLASSEXTEND = "native nativesdk"

```

SRCREV should be updated to the wanted commit version.