# Maintainer: Bernhard Landauer <bernhard[at]manjaro[dot]org>
# Contributor: Helmut Stult

pkgname=manjaro-arm-tools
pkgver=2.10.9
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
sha256sums=('1591214ca43e04cc1890b3e38c056558cd9aef2fcb68acf89a974d0ea0d3d4ab')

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
