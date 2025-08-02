pkgname=parchlinux-keyring
pkgver=2025
pkgrel=8
pkgdesc='ParchLinux keyring'
arch=('any')
url='https://ParchLinux.com/'
license=('GPL')
install="${pkgname}.install"
source=('Makefile'
        'parchlinux.gpg'
        'parchlinux-revoked'
        'parchlinux-trusted')
validpgpkeys=('69CD7BA4303574EF117ED6B57FEEEAF2FE5C479D'  # Sohrab Behdani
              '1326599E2A67D9C0707B2DB8672DDB664B583A42'  # Parsa Sedighi
              )

sha512sums=('SKIP'
    'SKIP'
    'SKIP'
    'SKIP'
    )

package() {
	cd "${srcdir}"
	make PREFIX=/usr DESTDIR=${pkgdir} install
}
