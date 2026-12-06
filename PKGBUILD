# Maintainer: BlackCherry <blackcherry at danwin1210 dot de>

pkgname=mangowm-wlonly
stablecommit=860d182e5cab6be64d2aa048353d3ba4ad43c9b3
pkgver='0.19.11'
pkgrel=1
pkgdesc="mangowm without scenefx"
url="https://github.com/toki83w/mango/tree/wl-only"
arch=("x86_64" "aarch64")
license=("GPL-3.0")
depends=(
    glibc
    'wayland>=1.23.1'
    'libinput>=1.27.1'
    libdrm
    pixman
    libxkbcommon
    pcre2
    pango
    cjson
    libxcb
    xorg-xwayland
    'libwlroots-0.20.so'
    libglvnd
)

makedepends=(
    git
    meson
    ninja
    'wayland-protocols>=1.41'
)

provides=(mangowm wayland-compositor)
conflicts=(mangowm mangowm-git)
source=("$pkgname::git+https://github.com/toki83w/mango.git#commit=$stablecommit")
md5sums=('SKIP')

build() {
    arch-meson --wipe "$pkgname" build
    ninja -C build
}

package() {
    DESTDIR="$pkgdir/" ninja -C build install
}
