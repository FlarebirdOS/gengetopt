pkgname=gengetopt
pkgver=2.23
pkgrel=1
pkgdesc="A tool to write command line option parsing code for C programs"
arch=('x86_64')
url="https://www.gnu.org/software/gengetopt/gengetopt.html"
license=('GPL-3.0-or-later')
depends=('gcc-libs')
options=('!docs' '!makeflags')
source=(https://ftp.gnu.org/gnu/gengetopt/${pkgname}-${pkgver}.tar.xz)
sha256sums=(b941aec9011864978dd7fdeb052b1943535824169d2aa2b0e7eae9ab807584ac)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
