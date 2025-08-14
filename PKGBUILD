# Maintainer: Iarom Madden <mail at iarom dot org>

pkgname=sapling
_ver="0.2.20241203-120811+a2174689"
pkgver="${_ver//-/.}"
pkgrel=1
pkgdesc="Sapling SCM"
arch=('x86_64')
license=('GPL2')
url="https://sapling-scm.com/"
depends=( 'curl' 'nodejs' 'python310' 'github-cli')
# NOTE: namcap(1) reports various missing python libs from scanning the package, but
#  this binary actually vendors them in. The resulting sl(1)
#  program runs fine without those libraries installed systemwide.
optdepends=('watchman' 'github-cli')
provides=('sapling')
conflicts=('sapling' 'sapling-scm' 'sapling-scm-bin')

options=('!strip')

source=("https://github.com/facebook/sapling/releases/download/$_ver/sapling_${_ver}_amd64.Ubuntu22.04.deb")
sha256sums=('c3a63c46b7d380266085262f8ba0876d95efaa45728c84b5fc44f467134d7bee')

package() {
	cd "${srcdir}"
	tar --use-compress-program=unzstd -xvf data.tar.zst --no-same-owner -C "${pkgdir}"
	chmod -R go-w "${pkgdir}"
}
