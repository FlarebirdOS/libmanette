pkgname=(
  libmanette
  libmanette-docs
)
pkgbase=libmanette
pkgver=0.2.13
pkgrel=1
pkgdesc="Simple GObject game controller library"
arch=('x86_64')
url="https://gnome.pages.gitlab.gnome.org/libmanette/"
license=('LGPL-2.1-or-later')
depends=(
    'gcc-libs'
    'glib2'
    'glibc'
    'hidapi'
    'libevdev'
    'libgudev'
)
makedepends=(
    'git'
    'gobject-introspection'
    'meson'
    'python-gi-docgen'
    'vala'
)
source=(git+https://gitlab.gnome.org/GNOME/libmanette.git#tag=${pkgver})
sha256sums=(7ffa3e62bc27b2d140e15646a92ca9602303ec42ec2f2ac4c3901112062ee0d8)

build() {
    cd ${pkgbase}

    local meson_args=(
        -D doc=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_libmanette() {
    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    _pick doc ${pkgdir}/usr/share/doc
}

package_libmanette-docs() {
    pkgdesc+=" (documentation)"
    depends=()

    mv doc/* ${pkgdir}
}
