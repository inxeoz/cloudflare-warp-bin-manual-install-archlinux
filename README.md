# cloudflare-warp-bin (Arch Linux)

Install Cloudflare WARP on Arch Linux using the local `.deb` shipped in this folder.

## Prerequisites

- Arch Linux (x86_64)
- `base-devel` and `git` (`sudo pacman -S base-devel git`)
- The package source directory `cloudflare-warp-bin/` (AUR PKGBUILD)
- The downloaded Debian package `cloudflare-warp_<version>_amd64.deb`

## Steps

### 1. Get the source (PKGBUILD)

Clone or copy the AUR package directory:

```bash
git clone https://aur.archlinux.org/cloudflare-warp-bin.git
cd cloudflare-warp-bin
```

Or use the directory already present in this project (`cloudflare-warp-bin/`).

### 2. Obtain the `.deb`

Download from: https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/download/

Download the Debian package from Cloudflare (or use the one already in this folder):

```bash
# example filename
cloudflare-warp_2026.8.2115.0_amd64.deb
```

Place it next to the PKGBUILD.

### 3. Match the filename the PKGBUILD expects

The PKGBUILD expects `${pkgname}-${pkgver}.deb`, i.e. `cloudflare-warp-bin-<version>.deb`.
Symlink your `.deb` to that name (no copy needed):

```bash
ln -sf /path/to/cloudflare-warp_2026.8.2115.0_amd64.deb \
       ./cloudflare-warp-bin-2026.8.2115.0.deb
```

### 4. Build the Arch package

```bash
makepkg --skipchecksums
```

This produces `cloudflare-warp-bin-<version>-1-x86_64.pkg.tar.zst`.

### 5. Install

```bash
sudo pacman -U cloudflare-warp-bin-<version>-1-x86_64.pkg.tar.zst
```

### 6. Start the service

```bash
sudo systemctl enable --now warp-svc.service
# optional taskbar
systemctl --user enable --now warp-taskbar
```

### 7. Use the CLI

```bash
warp-cli registration new
warp-cli connect
warp-cli status
```

## Updating later

1. Download the new `.deb`.
2. Update `pkgver` in `PKGBUILD`.
3. Symlink the new `.deb` to `cloudflare-warp-bin-<newver>.deb`.
4. `makepkg --skipchecksums`
5. `sudo pacman -U cloudflare-warp-bin-<newver>-1-x86_64.pkg.tar.zst`

Or retry `paru -S cloudflare-warp-bin` / `yay -S cloudflare-warp-bin` if the upstream download URL is working again.

## Alternative: fetch PKGBUILD with paru

Instead of cloning manually, you can download the PKGBUILD with paru:

```bash
paru -G cloudflare-warp-bin
cd cloudflare-warp-bin
```

Then continue from step 2 (obtain the `.deb`) above.
