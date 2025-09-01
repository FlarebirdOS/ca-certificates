pkgname=ca-certificates
pkgver=$(date -u --iso | sed 's@-@@g')
pkgrel=1
pkgdesc="The ca-certificates package containt utilities for working with certificates and contains the default BLFS Mozilla CAs."
arch=('x86_64')
url="https://github.com/lfs-book/make-ca"
license=(
    'MIT'
    'GPL-3.0-or-later'
)
depends=(
    'make-ca'
    'openssl'
    'p11-kit'
)
source=(http://www.cacert.org/certs/root.crt
    http://www.cacert.org/certs/class3.crt)
sha256sums=(c0e0773a79dceb622ef6410577c19c1e177fb2eb9c623a49340de3c9f1de2560
    f5badaa5da1cc05b110a9492455a2c2790d00c7175dcf3a7bcb5441af71bf84f)

package() {

    install -vdm755 ${pkgdir}/etc/ssl/local

    openssl x509 -in ${srcdir}/root.crt -text -fingerprint -setalias "CAcert Class 1 root" \
        -addtrust serverAuth -addtrust emailProtection -addtrust codeSigning \
        > ${pkgdir}/etc/ssl/local/CAcert_Class_1_root.pem
    openssl x509 -in ${srcdir}/class3.crt -text -fingerprint -setalias "CAcert Class 3 root" \
        -addtrust serverAuth -addtrust emailProtection -addtrust codeSigning \
        > ${pkgdir}/etc/ssl/local/CAcert_Class_3_root.pem

    /usr/sbin/make-ca -g -D  ${pkgdir}

    install -vdm755 ${pkgdir}/etc/profile.d
    cat > ${pkgdir}/etc/profile.d/pythoncerts.sh << "EOF"
#
# /etc/profile.d/pythoncerts.sh
#

export _PIP_STANDALONE_CERT=/etc/pki/tls/certs/ca-bundle.crt
EOF

    chmod 755 ${pkgdir}/etc/ssl/certs
}
