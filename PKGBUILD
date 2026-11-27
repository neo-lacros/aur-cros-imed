# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgbase=cros-imed
pkgname=('cros-imed' 'cros-ime-plugin-mozc' 'cros-ime-plugin-cjk' 'cros-ime-plugin-rulebased')
pkgver=0.1.0
pkgrel=1
pkgdesc='ChromeOS IME daemon with Wayland, IBus, XIM, and Proto-Mode support'
arch=('x86_64')
url='https://github.com/neo-lacros/cros-imed'
license=('BSD-3-Clause')
makedepends=(
  'clang'
  'git'
  'pkgconf'
  'wayland'
  'wayland-protocols'
  'dbus'
  'freetype2'
  'fontconfig'
)
source=(
  'cros-imed::git+https://github.com/neo-lacros/cros-imed.git#tag=v${pkgver}'
)
sha256sums=('SKIP')

build() {
  cd "${srcdir}/cros-imed"
  make -j"$(nproc)"
}

check() {
  cd "${srcdir}/cros-imed"
  ./build/cros-imed --self-test
}

package_cros-imed() {
  pkgdesc='ChromeOS IME daemon with Wayland, IBus, XIM, and Proto-Mode support'
  depends=('gcc-libs' 'glibc' 'dbus' 'wayland' 'freetype2' 'fontconfig')
  optdepends=(
    'cros-ime-decoder-bin: ChromeOS proprietary Proto-Mode IME decoder backend'
    'cros-ime-plugin-mozc: Mozc IME plugin'
    'cros-ime-plugin-cjk: CJK IME plugin'
    'cros-ime-plugin-rulebased: Rule-based IME plugin'
  )

  cd "${srcdir}/cros-imed"
  install -Dm755 build/cros-imed "${pkgdir}/usr/bin/cros-imed"
  install -Dm755 build/cros-imectl "${pkgdir}/usr/bin/cros-imectl"
  install -Dm755 build/cros-imed-ui "${pkgdir}/usr/bin/cros-imed-ui"
  install -Dm644 include/cros_ime/engine_plugin.h "${pkgdir}/usr/include/cros-imed/engine_plugin.h"
  install -Dm644 systemd/cros-imed.service "${pkgdir}/usr/lib/systemd/user/cros-imed.service"
  install -Dm644 README.md "${pkgdir}/usr/share/doc/cros-imed/README.md"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/cros-imed/LICENSE"
}

package_cros-ime-plugin-mozc() {
  pkgdesc='Mozc IME plugin for cros-imed'
  depends=('cros-imed')

  cd "${srcdir}/cros-imed"
  install -Dm755 build/plugins/libcros_ime_mozc.so "${pkgdir}/usr/lib/cros-imed/plugins/libcros_ime_mozc.so"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/cros-ime-plugin-mozc/LICENSE"
}

package_cros-ime-plugin-cjk() {
  pkgdesc='CJK IME plugin for cros-imed'
  depends=('cros-imed')

  cd "${srcdir}/cros-imed"
  install -Dm755 build/plugins/libcros_ime_cjk.so "${pkgdir}/usr/lib/cros-imed/plugins/libcros_ime_cjk.so"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/cros-ime-plugin-cjk/LICENSE"
}

package_cros-ime-plugin-rulebased() {
  pkgdesc='Rule-based IME plugin for cros-imed'
  depends=('cros-imed')

  cd "${srcdir}/cros-imed"
  install -Dm755 build/plugins/libcros_ime_rulebased.so "${pkgdir}/usr/lib/cros-imed/plugins/libcros_ime_rulebased.so"
  install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/cros-ime-plugin-rulebased/LICENSE"
}
