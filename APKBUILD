# Contributor: Marios Fakiolas <m.fakiolas@hotmail.gr>
# Maintainer: Marios Fakiolas <m.fakiolas@hotmail.gr>
pkgname=pq-doctor
pkgver=0.56.0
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
295eaf7c00dbf6bc5a0dda55bd06cf2892c9f3efd850dc57542b37e71c1e40136b4da836b9af247823c97d4363d3b2e025d3b9872b6ab86997980807a4fb40ab  pq-doctor-0.56.0.tar.gz
"
