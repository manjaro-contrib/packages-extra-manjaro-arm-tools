# Maintainer: Bernhard Landauer <bernhard[at]manjaro[dot]org>
# Contributor: Helmut Stult

pkgname=manjaro-arm-tools
pkgver=2.10.8
pkgrel=1
pkgdesc="Scripts for building Manjaro-ARM packages and images"
arch=('any')
url="https://gitlab.manjaro.org/manjaro-arm/applications/manjaro-arm-tools"
license=('GPL3')
backup=("etc/$pkgname/$pkgname.conf")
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
sha256sums=('9499aea2a2d39838d4bc9ffe175450ad2c9ef85dad0cd3e533e584c41fdeded5')

package() {
    cd "$pkgname-$pkgver"
    install -dm777 "$pkgdir/usr/share/$pkgname/lib"
    install -dm777 "$pkgdir/usr/share/$pkgname/profiles"
    install -dm777 "$pkgdir/var/lib/$pkgname"/{img,pkg,tmp}
    install -dm777 "$pkgdir/var/cache/$pkgname"/{img,pkg,pkg/pkgcache}
    install -Dm755 lib/* -t "$pkgdir/usr/share/$pkgname/lib/"
    install -Dm755 bin/* -t "$pkgdir/usr/bin/"
    install -Dm644 "lib/$pkgname.conf" -t "$pkgdir/etc/$pkgname/"
}
