# Maintainer: Helmut Stult <helmut[at]manjaro[dot]org>
# Maintainer: Bernahrd Landauer <bernhard[at]manjaro[dot]org>

pkgname=manjaro-arm-tools
pkgver=2.9.3
pkgrel=1
pkgdesc="Scripts for building Manjaro-ARM packages and images"
arch=('any')
url="https://gitlab.manjaro.org/manjaro-arm/applications/$pkgname"
license=('GPL3')
backup=('etc/manjaro-arm-tools/manjaro-arm-tools.conf')
depends=('arch-install-scripts'
    'gawk'
    'git'
    'gptfdisk'
    'manjaro-arm-qemu-static'
    'parted'
    'xz'
    'zip')
optdepends=('bmap-tools: create bmap files')
source=("$url/-/archive/$pkgver/$pkgname-$pkgver.tar.gz")
sha256sums=('4b6357b02f3362f7530e7ea4568f7cbfd3ba4cef0c701d677474c279367e07ac')

package() {
    install -dm777 $pkgdir/usr/share/$pkgname/lib
    install -dm777 $pkgdir/usr/share/$pkgname/profiles
    install -d $pkgdir/usr/bin
    install -d $pkgdir/etc/manjaro-arm-tools/
    install -dm777 $pkgdir/var/lib/$pkgname/pkg
    install -dm777 $pkgdir/var/lib/$pkgname/img
    install -dm777 $pkgdir/var/lib/$pkgname/tmp
    install -dm777 $pkgdir/var/cache/$pkgname/pkg
    install -dm777 $pkgdir/var/cache/$pkgname/pkg/pkg-cache
    install -dm777 $pkgdir/var/cache/$pkgname/img
    install -Dm755 $srcdir/$pkgname-${pkgver}/lib/* $pkgdir/usr/share/$pkgname/lib/
    install -Dm755 $srcdir/$pkgname-${pkgver}/bin/* $pkgdir/usr/bin/
    install -Dm755 $srcdir/$pkgname-${pkgver}/lib/manjaro-arm-tools.conf $pkgdir/etc/manjaro-arm-tools/
}
