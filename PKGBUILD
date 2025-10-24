pkgname=ktextwidgets
pkgver=6.19.0
pkgrel=1
pkgdesc="Advanced text editing widgets"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'kcompletion'
    'kconfig'
    'ki18n'
    'kwidgetsaddons'
    'qt6-qtbase'
    'qt6-qtspeech'
    'sonnet'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(d9fa49ee95cf03321d2b2d89bd6952734323b75a2d983b97702d14bce4809f16)

build() {
    cd ${pkgname}-${pkgver}

local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
