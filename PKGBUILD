# PKGBUILD für CachyOS / Arch Linux: Ontime (Fork ThommiTechnik2) als Desktop-App
#
# Bauen und installieren (im Ordner dieser Datei):
#   makepkg -si
# Aktualisieren auf den neuesten Stand des Forks (master): dasselbe noch einmal.
#
# Ontime ist JavaScript (Node.js/Electron). Die CachyOS-Compilerflags aus /etc/makepkg.conf
# wirken hier praktisch nicht: Electron kommt fertig gebaut, der eigene Code wird nicht kompiliert.

pkgname=ontime-thommi-git
_repo=ontime
pkgver=r0
pkgrel=1
pkgdesc="Ontime (Fork mit OBS-Output und den Views Kameras/Aufnahme) als Desktop-App"
arch=('x86_64')
url="https://github.com/ThommiTechnik2/ontime"
license=('GPL-3.0-or-later')
depends=('gtk3' 'nss' 'alsa-lib' 'libdrm' 'mesa' 'libxss' 'libxtst')
makedepends=('git' 'nodejs-lts-krypton' 'pnpm')   # Node 24, wie Ontime es verlangt
provides=('ontime')
conflicts=('ontime' 'ontime-bin')
options=('!strip' '!debug')   # Electron-Bundle unverändert lassen
source=("${_repo}::git+${url}.git#branch=master")
sha256sums=('SKIP')

pkgver() {
  cd "${_repo}"
  local ver
  ver="$(sed -n 's/.*"version": "\([^"]*\)".*/\1/p' package.json | head -1)"
  printf "%s.r%s.%s" "${ver}" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

build() {
  cd "${_repo}"
  export TURBO_TELEMETRY_DISABLED=1
  export ELECTRON_CACHE="${srcdir}/cache/electron"
  export ELECTRON_BUILDER_CACHE="${srcdir}/cache/electron-builder"

  pnpm install --frozen-lockfile
  pnpm build

  # Nur den entpackten App-Ordner bauen (kein AppImage)
  pnpm --filter ontime-electron exec electron-builder --publish=never --linux dir --x64
}

package() {
  local app="${srcdir}/${_repo}/apps/electron/dist/linux-unpacked"

  install -dm755 "${pkgdir}/opt/ontime"
  cp -a "${app}/." "${pkgdir}/opt/ontime/"

  install -dm755 "${pkgdir}/usr/bin"
  ln -s /opt/ontime/ontime-electron "${pkgdir}/usr/bin/ontime"

  install -Dm644 "${srcdir}/${_repo}/apps/electron/src/assets/icon.png" \
    "${pkgdir}/usr/share/icons/hicolor/512x512/apps/ontime.png"

  install -Dm644 /dev/stdin "${pkgdir}/usr/share/applications/ontime.desktop" <<'EOF'
[Desktop Entry]
Type=Application
Name=Ontime
Comment=Rundown und Zeitsteuerung für Live-Produktionen
Exec=/usr/bin/ontime
Icon=ontime
Terminal=false
Categories=AudioVideo;Utility;
StartupWMClass=ontime
EOF
}
