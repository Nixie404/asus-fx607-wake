# Maintainer: Nixie404 <tudormares30@gmail.com>
pkgname=fx607-gpe02-dkms
pkgver=0.1.1
pkgrel=1
pkgdesc='Experimental ASUS FX607VJ BIOS 340/341 GPE02 lid wake workaround'
arch=('x86_64')
license=('GPL-2.0-only')
install=fx607-gpe02.install
depends=('dkms' 'systemd' 'kmod')
optdepends=('linux-headers: headers for the standard Arch kernel'
            'linux-lts-headers: headers for the Arch LTS kernel')
source=('fx607_gpe02.c' 'Makefile' 'dkms.conf' 'fx607-gpe02.service'
        'check-platform' 'README.md' 'LICENSE')
# Populated with real hashes by scripts/update-arch-checksums.py.
sha256sums=('817a17e8004754151ec68d0ba705f70fd40acbb247d5921d789ececcf20ef9fb'
            'a090a95bd3f767d0cfc6a29e4c9b711da544e93842946a69ecc087c15814333f'
            '4d27915497bb9eaa4d055b385ce80a3bc391c50f50e587373d090441cae3c47c'
            '0751285be1da717d3c1108709a9e366431b67ef90cc434b5814d9d6d01cd090b'
            '6f00ae6f4fc49ddb6c86a30c7d1353f726fb995d0825129a194b111c59d58d97'
            'a03d67d397648f0e1d866d6315bde87a209960faa80852099ab0a8a20552c31e'
            'edaef632cbb643e4e7a221717a6c441a4c1a7c918e6e4d56debc3d8739b233f6')

package() {
    install -Dm644 "$srcdir/fx607_gpe02.c" "$pkgdir/usr/src/fx607-gpe02-$pkgver/fx607_gpe02.c"
    install -Dm644 "$srcdir/Makefile" "$pkgdir/usr/src/fx607-gpe02-$pkgver/Makefile"
    install -Dm644 "$srcdir/dkms.conf" "$pkgdir/usr/src/fx607-gpe02-$pkgver/dkms.conf"
    install -Dm755 "$srcdir/check-platform" "$pkgdir/usr/lib/fx607-gpe02/check-platform"
    install -Dm644 "$srcdir/fx607-gpe02.service" "$pkgdir/usr/lib/systemd/system/fx607-gpe02.service"
    install -Dm644 "$srcdir/README.md" "$pkgdir/usr/share/doc/$pkgname/README.md"
    install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
