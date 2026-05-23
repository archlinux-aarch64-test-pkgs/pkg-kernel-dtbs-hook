pkgname=kernel-dtbs-hook
pkgver=0.1.0
pkgrel=1
pkgdesc='Installs kernel device tree binaries to /boot/dtb after pacman transactions'
arch=('any')
url='https://github.com/archlinux-aarch64-test-pkgs/pkg-kernel-dtbs-hook'
license=('GPL-2.0-only')
depends=('bash' 'coreutils')
source=(
  '90-kernel-dtbs-install.hook'
  'kernel-dtbs-install'
)
sha256sums=(
  '65dbfc4c71425342a6a972754597a7a0971b59bb2c5afb216798dd6becd7b4d1'
  '57bdf3c0b973bd3b5a90f253233a643b843f6a009250fcb2726a1bf6b36ac263'
)

package() {
  install -Dm644 '90-kernel-dtbs-install.hook' \
    "${pkgdir}/usr/share/libalpm/hooks/90-kernel-dtbs-install.hook"
  install -Dm755 'kernel-dtbs-install' \
    "${pkgdir}/usr/share/libalpm/scripts/kernel-dtbs-install"
}

# vim:set ts=8 sts=2 sw=2 et:
