pkgname=wayland-utils
pkgver=1.2.0
pkgrel=1
pkgdesc="Wayland tools to display information about current compositor"
arch=('x86_64')
url="https://gitlab.freedesktop.org/wayland/wayland-utils"
license=('MIT')
depends=(
    'glibc'
    'libdrm'
    'wayland'
)
makedepends=(
    'meson'
    'wayland-protocols'
)
source=(https://gitlab.freedesktop.org/wayland/wayland-utils/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(2ccc0d31c7327f3739322d643e13c1346f2485ae860e837cf58524346d89566c)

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
