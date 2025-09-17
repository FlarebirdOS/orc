pkgname=orc
pkgver=0.4.41
pkgrel=1
pkgdesc="Optimized Inner Loop Runtime Compiler"
arch=('x86_64')
url="https://gstreamer.freedesktop.org/modules/orc.htm"
license=('BSD-3-Clause')
depends=('glibc')
makedepends=(
    'gtk-doc'
    'meson'
    'valgrind'
)
source=(https://gitlab.freedesktop.org/gstreamer/orc/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(5ae39f7d715a0b358e54c94ac7a4adceca31f9f3ea199a059a53b9219611fe66)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
