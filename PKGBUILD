pkgname=ripgrep
pkgver=15.1.0
pkgrel=1
pkgdesc="A search tool that combines the usability of ag with the raw speed of grep"
arch=('x86_64')
url="https://github.com/BurntSushi/ripgrep"
license=('MIT OR Unlicense')
depends=(
    'gcc-libs'
    'glibc'
    'pcre2'
)
makedepends=('rust')
source=(https://github.com/BurntSushi/ripgrep/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(046fa01a216793b8bd2750f9d68d4ad43986eb9c0d6122600f993906012972e8)

build() {
    cd ${pkgname}-${pkgver}

    cargo build --release --locked --features 'pcre2'
}

package() {
    cd ${pkgname}-${pkgver}

    install -vDm755 -t ${pkgdir}/usr/bin target/release/rg

    install -vdm755 ${pkgdir}/usr/share/zsh/site-functions
    target/release/rg --generate complete-zsh > ${pkgdir}/usr/share/zsh/site-functions/_rg

    install -vdm755 ${pkgdir}/usr/share/bash-completion/completions
    target/release/rg --generate complete-bash > ${pkgdir}/usr/share/bash-completion/completions/rg

    install -vdm755 ${pkgdir}/usr/share/fish/vendor_completions.d
    target/release/rg --generate complete-fish > ${pkgdir}/usr/share/fish/vendor_completions.d/rg.fish

    install -vdm755 ${pkgdir}/usr/share/man/man1
    target/release/rg --generate man > ${pkgdir}/usr/share/man/man1/rg.1
}
