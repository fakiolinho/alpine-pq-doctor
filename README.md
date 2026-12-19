# pq-doctor (Alpine aports)

APKBUILD for [pq-doctor](https://github.com/fakiolinho/pq-doctor), intended for
`testing/pq-doctor` in Alpine aports.

The recipe builds from the v0.24.0 GitHub source archive with Alpine's Rust
toolchain, runs the test suite, and installs the binary, license, docs, shell
completions and man page. `cargo fetch --locked`, `cargo auditable build
--release --frozen` and `cargo test --frozen` were verified on Alpine 3.25.

## Submit to Alpine aports

Requires GitLab access at gitlab.alpinelinux.org:

```bash
git clone https://gitlab.alpinelinux.org/alpine/aports.git
mkdir -p aports/testing/pq-doctor
cp APKBUILD aports/testing/pq-doctor/
cd aports/testing/pq-doctor
abuild checksum
abuild -r
```

Then commit on a branch, push to your fork and open a merge request against
`alpine/aports`.
