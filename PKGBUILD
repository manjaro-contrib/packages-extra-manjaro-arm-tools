# Maintainer: Dan Johansen <strit@manjaro.org>
# Contributor: Helmut Stult <helmut[at]manjaro[dot]org>

pkgname=manjaro-arm-tools
pkgver=2.8.2
pkgrel=1
pkgdesc="Scripts for building Manjaro-ARM packages and images"
arch=('any')
url="https://gitlab.manjaro.org/manjaro-arm/applications/$pkgname"
license=('GPL3')
backup=('etc/manjaro-arm-tools/manjaro-arm-tools.conf')
depends=('arch-install-scripts'
    'git'
    'gptfdisk'
    'manjaro-arm-qemu-static'
    'parted'
    'xz'
    'zip')
source=("$url/-/archive/$pkgver/$pkgname-$pkgver.tar.gz")
sha256sums=('9208dea9c0d6a3da922024de640c9927ff5d004e65f5d483e87a3a4641fb7e8a')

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
