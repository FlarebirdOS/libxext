pkgname=libxext
pkgver=1.3.6
pkgrel=1
pkgdesc="X11 miscellaneous extensions library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/lib/libxext"
license=('LicenseRef-libxext')
depends=(
    'glibc'
    'libx11'
    'xorgproto'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/lib/libXext-${pkgver}.tar.xz)
sha256sums=(edb59fa23994e405fdc5b400afdf5820ae6160b94f35e3dc3da4457a16e89753)

build() {
    cd libXext-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --disable-static
        --docdir=/usr/share/doc/libXext-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXext-${pkgver}

    make DESTDIR=${pkgdir} install
}
