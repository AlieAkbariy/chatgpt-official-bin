# Maintainer: YOUR NAME <YOUR EMAIL>

pkgname=chatgpt-official-bin
_pkgname=chatgpt

pkgver=26.825.51511
pkgrel=1

pkgdesc="Official ChatGPT desktop application by OpenAI"
arch=('x86_64')

url="https://developers.openai.com/codex/app"

license=('custom')

depends=(
    'alsa-lib'
    'at-spi2-core'
    'atk>=2.32.0'
    'cairo'
    'gdk-pixbuf2>=2.36.9'
    'gtk3'
    'gvfs'
    'httrack'
    'kde-cli-tools'
    'lib32-gcc-libs'
    'libcups'
    'libdrm'
    'libgl'
    'libnotify'
    'libusb'
    'libx11'
    'libxcb'
    'libxcomposite'
    'libxdamage'
    'libxext'
    'libxfixes'
    'libxkbcommon>=0.5.0'
    'libxrandr'
    'loongarch64-linux-gnu-gcc'
    'mesa>=17.1.0rc2'
    'nspr'
    'nss'
    'pango'
    'qt5-base'
    'qt6-base'
    'smolvm'
    'trash-cli'
    'vulkan-mesa-layers'
    'wasi-libc'
    'xdg-utils'
)

optdepends=(
    'apparmor: AppArmor security profile support'
    'git: Git integration'
    'libgnome-keyring: GNOME Keyring integration'
    'pulseaudio: PulseAudio support'
)

provides=(
    'chatgpt'
)

conflicts=(
    'chatgpt'
    'chatgpt-bin'
)

backup=(
    'etc/apparmor.d/chatgpt'
)

options=(
    '!strip'
)

source=(
    "chatgpt-${pkgver}.deb::https://persistent.oaistatic.com/codex-app-prod/linux/deb/latest/chatgpt_amd64.deb"
)

sha256sums=(
    'SKIP'
)

package() {
    cd "$srcdir"

    # Extract the Debian package.
    bsdtar -xf "chatgpt-${pkgver}.deb"

    # Create package root.
    install -d "$pkgdir"

    # Extract the actual application files.
    if [[ -f data.tar.zst ]]; then
        bsdtar -xf data.tar.zst -C "$pkgdir"
    elif [[ -f data.tar.xz ]]; then
        bsdtar -xf data.tar.xz -C "$pkgdir"
    elif [[ -f data.tar.gz ]]; then
        bsdtar -xf data.tar.gz -C "$pkgdir"
    elif [[ -f data.tar.bz2 ]]; then
        bsdtar -xf data.tar.bz2 -C "$pkgdir"
    else
        echo "ERROR: Unable to find data.tar.* inside the Debian package."
        return 1
    fi
}