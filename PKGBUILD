_pkgname=SDL_net
_branch=wiiu-release-2.2.x
pkgname=wiiu-sdl2_net-dkosmari
conflicts=("wiiu-sdl2_net")
provides=("wiiu-sdl2_net")
pkgver=2.2.0.r8.ga25b87d
pkgrel=1
pkgdesc="SDL2 portable network library."
arch=('any')
url="https://github.com/libsdl-org/SDL_net"
license=("zlib")
options=(!buildflags !strip libtool staticlibs)
makedepends=('wiiu-pkg-config' 'dkp-toolchain-vars')
groups=('wiiu-portlibs' 'wiiu-sdl2-libs')
depends=(
  'wiiu-sdl2'
)
source=("${_pkgname}::git+https://github.com/dkosmari/SDL_net#branch=${_branch}")

pkgver() {
    cd "${srcdir}/${_pkgname}"

    PKG_VER=$(git describe --tags)
    PKG_MAJOR=$(echo "$PKG_VER" | sed "s/^release-\([0-9]*\).*/\1/")
    PKG_MINOR=$(echo "$PKG_VER" | sed "s/^release-[0-9]*\.\([0-9]*\).*/\1/")
    PKG_PATCH=$(echo "$PKG_VER" | sed "s/^release-[0-9]*\.[0-9]*\.\([0-9]*\).*/\1/")
    PKG_SUFFIX=$(echo "$PKG_VER" | sed "s/^release-[0-9]*\.[0-9]*\.[0-9]*-\(.*\)/\1/")

    printf "%d.%d.%d.r%s" "$PKG_MAJOR" "$PKG_MINOR" "$PKG_PATCH" "${PKG_SUFFIX/-/.}"
}

build() {
    cd "${srcdir}/${_pkgname}"

    autoreconf

    source "${DEVKITPRO}/wiiuvars.sh"

    ./configure \
        --prefix="${PORTLIBS_PREFIX}" \
        --host=powerpc-eabi \
        --disable-shared \
        --enable-static \
        --disable-examples \
        --disable-sdltest \
        --with-sdl-prefix=${PORTLIBS_PREFIX}

    make
}

package() {
    cd "${srcdir}/${_pkgname}"

    source "${DEVKITPRO}/wiiuvars.sh"

    make install DESTDIR="${pkgdir}"

    # License
    install -Dm644 "LICENSE.txt" "${pkgdir}/${PORTLIBS_PREFIX}/licenses/${pkgname}/LICENSE.txt"
}

sha256sums=('SKIP')
