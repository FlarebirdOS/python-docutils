pkgname=python-docutils
pkgver=0.22
pkgrel=1
pkgdesc="Set of tools for processing plaintext docs into formats such as HTML, XML, or LaTeX"
arch=('x86_64')
url="http://docutils.sourceforge.net"
license=(
    'CC0-1.0'
    'BSD-2-Clause'
    'GPL-3.0-or-later'
    'Python-2.0'
)
depends=('python')
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
    'python-setuptools'
)
source=(https://sourceforge.net/projects/docutils/files/docutils/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(ba9d57750e92331ebe7c08a1bbf7a7f8143b86c476acd51528b042216a6aad0f)

build() {
    cd  ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd  ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
