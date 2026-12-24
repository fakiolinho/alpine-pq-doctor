# Contributor: Marios Fakiolas <m.fakiolas@hotmail.gr>
# Maintainer: Marios Fakiolas <m.fakiolas@hotmail.gr>
pkgname=pq-doctor
pkgver=0.54.0
pkgrel=0
pkgdesc="Post-quantum readiness audit for hosts, endpoints, containers, Kubernetes and clouds"
url="https://fakiolinho.github.io/pq-doctor/"
arch="all"
license="MIT"
makedepends="
	cargo
	cargo-auditable
	cmake
	"
source="https://github.com/fakiolinho/pq-doctor/archive/v$pkgver/pq-doctor-$pkgver.tar.gz"

prepare() {
	default_prepare
	cargo fetch --target="$CTARGET" --locked
}

build() {
	cargo auditable build --release --frozen
}

check() {
	cargo test --frozen
}

package() {
	install -Dm755 target/release/pq-doctor \
		-t "$pkgdir"/usr/bin/
	install -Dm644 LICENSE \
		-t "$pkgdir"/usr/share/licenses/$pkgname/
	install -Dm644 README.md \
		-t "$pkgdir"/usr/share/doc/$pkgname/
	mkdir -p "$pkgdir"/usr/share/bash-completion/completions
	target/release/pq-doctor completions bash > \
		"$pkgdir"/usr/share/bash-completion/completions/pq-doctor
	mkdir -p "$pkgdir"/usr/share/zsh/site-functions
	target/release/pq-doctor completions zsh > \
		"$pkgdir"/usr/share/zsh/site-functions/_pq-doctor
	mkdir -p "$pkgdir"/usr/share/fish/vendor_completions.d
	target/release/pq-doctor completions fish > \
		"$pkgdir"/usr/share/fish/vendor_completions.d/pq-doctor.fish
	mkdir -p "$pkgdir"/usr/share/man/man1
	target/release/pq-doctor man > \
		"$pkgdir"/usr/share/man/man1/pq-doctor.1
	gzip -9 "$pkgdir"/usr/share/man/man1/pq-doctor.1
}

sha512sums="
687046a3815bb21d42a901324b6a36efca57a3af17dfa35848f4cef803da175dc57a42dfbacff5c0f5f79ead74edc3b7c0c8acc3e4e78544062be7b451aff8f3  pq-doctor-0.54.0.tar.gz
"
