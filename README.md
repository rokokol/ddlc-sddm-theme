<div align="center">

# DDLC theme for SDDM

**A Doki Doki Literature Club login screen** o(^▽^)o

<img src="theme/assets/sayori-sticker-calm.png" alt="Sayori" width="110"/>
<img src="theme/assets/monika-sticker-calm.png" alt="Monika" width="110"/>
<img src="theme/assets/natsuki-sticker-calm.png" alt="Natsuki" width="110"/>
<img src="theme/assets/yuri-sticker-calm.png" alt="Yuri" width="110"/>

![SDDM](https://img.shields.io/badge/SDDM-Theme_API_2.0-1D99F3?style=flat)
![Qt](https://img.shields.io/badge/Qt-6-41CD52?style=flat&logo=qt&logoColor=white)
![Nix](https://img.shields.io/badge/Nix-flake-7EBAE4?style=flat&logo=nixos&logoColor=white)
[![FlakeHub](https://img.shields.io/endpoint?url=https://flakehub.com/f/rokokol/ddlc-sddm-theme/badge)](https://flakehub.com/flake/rokokol/ddlc-sddm-theme)
[![palette](https://img.shields.io/badge/colours-ddlc--palette-FF80C0?style=flat)](https://github.com/rokokol/ddlc-palette)
[![license](https://img.shields.io/badge/code-MIT-3DA639?style=flat)](LICENSE)
[![assets](https://img.shields.io/badge/assets-Team_Salvato-FF80C0?style=flat)](ASSETS.md)
[![deviations](https://img.shields.io/badge/docs-deviations-555?style=flat)](DEVIATIONS.md)
[![build](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/build.yml/badge.svg)](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/build.yml)
[![debian](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-debian.yml/badge.svg)](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-debian.yml)
[![ubuntu](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-ubuntu.yml/badge.svg)](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-ubuntu.yml)
[![arch](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-arch.yml/badge.svg)](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-arch.yml)
[![fedora](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-fedora.yml/badge.svg)](https://github.com/rokokol/ddlc-sddm-theme/actions/workflows/distro-fedora.yml)

<img src="docs/screenshot-normal.png" alt="the login screen" width="720"/>

<img src="docs/demo.webp" alt="three wrong passwords in a row" width="720"/>

*three wrong passwords in a row — [the full recording](docs/demo.mp4)*

</div>

Plain QML and INI, no Nix interpolation inside the theme, so it installs on any distribution with an ordinary `cp`. Came over from **my rice, [rokokol/huix](https://github.com/rokokol/huix)**

## Contents

- [Failures accumulate](#failures-accumulate)
- [Install](#install)
  - [NixOS](#nixos)
  - [Any other distribution](#any-other-distribution)
- [Fonts](#fonts)
- [Configuration](#configuration)
- [Preview without logging out](#preview-without-logging-out)
- [Tests](#tests)
- [Layout](#layout)

## Failures accumulate

Every wrong password runs a glitch of about a second — the panel shakes, RGB-split through `QtQuick.Effects`, random scanlines, flickering corrupted text — and leaves a mark that does not go away

<div align="center">
<img src="docs/screenshot-glitch.png" alt="the wrong-password glitch" width="720"/>
</div>

| failure | what changes |
| --- | --- |
| **1st** | film grain appears, Sayori leaves, Yuri cuts, the background darkens a little |
| **2nd** | the even dot outlines break into ragged spikes, JPEG artefacts kick in, Yuri turns distorted |
| **3rd** | Just Monika |

<div align="center">
<img src="docs/screenshot-corrupted.png" alt="after two failures" width="420"/>
<img src="docs/screenshot-just-monika.png" alt="Just Monika" width="420"/>
</div>

In the easter egg only Monika remains, sliding to the centre while everyone else fades out. The background goes black, the dots turn red, and their drift comes to a smooth stop before accelerating the other way. "Just Monika" windows open across the screen one after another, each closing on click. A successful login clears it, and so does a minute of silence

## Install

### NixOS

```nix
{
  inputs.ddlc-sddm-theme.url = "github:rokokol/ddlc-sddm-theme";

  # in your configuration
  imports = [ inputs.ddlc-sddm-theme.nixosModules.default ];

  services.displayManager.sddm = {
    enable = true;
    wayland.enable = true;
  };

  ddlc.sddm.enable = true;
}
```

The module installs the theme and the cursors, selects them in the greeter and sets `QML_DISABLE_DISK_CACHE=1` — under `/nix/store` every file has mtime 1970, and without it Qt's QML cache serves the previous version of the theme forever

Everything this project owns lives under `ddlc.sddm`: `settings`, `package`, and `cursors.{enable,package,size}`. Enabling SDDM itself, Wayland and the compositor are not ours to own, so they stay where NixOS put them

### Any other distribution

```sh
git clone https://github.com/rokokol/ddlc-sddm-theme
cd ddlc-sddm-theme
sudo ./install.sh
```

With no flags it does everything: copies `theme/` into `/usr/share/sddm/themes/ddlc`, copies the cursors into `/usr/share/icons/sayori-cursors` and writes `/etc/sddm.conf.d/10-ddlc.conf` selecting both. Talk it out of that with `--no-configure` (leave `/etc` alone), `--no-cursors`, `--component theme|cursors|all` and `--prefix`

Nothing is ever installed behind your back: the script needs only coreutils, and if even that is missing it names what and how to get it, exactly, for your distribution — SDDM itself is not a dependency, just a warning when absent. Every path written is recorded in `share/ddlc-sddm-theme/install-manifest`, so the install is reversible, per component or whole:

```sh
sudo ./install.sh --uninstall --component cursors   # take just the cursors out
sudo ./install.sh --uninstall                       # take everything out, /etc included
```

Components are additive — installing one never touches the other — but re-running one converges it: a file a previous install of that component wrote and this run does not is swept away, and running with `--no-configure` removes a previously written SDDM config the same way

Tab completion for the installer's own flags is sourced from the checkout:

```sh
source completions/install.sh.bash   # bash
source completions/install.sh.zsh   # zsh
```

Package recipes can stage both `/usr` and `/etc` without duplicating the layout: `DESTDIR="$pkgdir" PREFIX=/usr ./install.sh`. A split package selects one side with `--component`

Nothing has to be built: the theme and the cursors are committed ready to use, so installing is a copy. ImageMagick and `xcursorgen` are only needed to regenerate the cursors from their source frames through `cursors/build-cursors.sh`

## Fonts

The theme sets its text in two families, and the power glyphs in a third:

- `font=Doki` — a font by 538Fonts that is not part of the game, free for personal use only, for all the text. It is **not** shipped. When it is installed the theme uses it as it is. When it is not, the same text is set in the bundled Nunito at its heaviest weight. Any other installed family works in its place
- Nunito — the fallback for `font`. It is bundled with the theme under its own licence, so a login screen that has no session fonts still reads well
- `iconFont=DepartureMono Nerd Font` — only the three power glyphs in the bottom right corner come from it. It is not shipped. Without a Nerd Font they render as boxes, so point this at whichever one you have

The weights of the bundled Nunito need a Qt that has the `font.variableAxes` property. On an older Qt the text still shows, in the font's lightest weight

## Configuration

Everything lives in the `[General]` block of `theme/theme.conf`, read from QML as `config.<key>`:

| key | default | what it does |
| --- | --- | --- |
| `font` | `Doki` | font family of all the text, used when installed, and the bundled Nunito otherwise |
| `iconFont` | `DepartureMono Nerd Font` | glyphs on the power buttons |
| `bgColor` | `#FFFFFF` | background |
| `accentPink` / `deepPink` | `#DD77BB` / `#BB5599` | borders and accents |
| `dotColor` | `#FFDBF0` | the dots |
| `corruptDot` | `#8C1132` | the dots in easter-egg mode |
| `dotSpacing` / `dotRadius` | `120` / `24` | the tile of the polka-dot paper, which holds two dots, and their radius; from [ddlc-themes](https://github.com/rokokol/ddlc-themes), like `bgColor` and `dotColor` |
| `scrollDuration` | `14000` | drift period of the background, ms |
| `panelColor` / `panelBorder` | `#FFFFFF` / `#FFBDE1` | login panel |
| `okOutline` | `#BB5599` | outline of the OK button |
| `textDark` / `textLight` | `#222222` / `#FFFFFF` | text on a light and on a pink ground |
| `errorRed` | `#CC0C29` | the failed-password line |
| `placeholderColor` | `#B59CA1` | prompt inside the empty password field |
| `rowHighlight` | `#FFDBF0` | selected row of the session list |
| `splitWarm` / `splitCool` | `#CC0C29` / `#72D0FA` | the two channels the RGB-split pulls apart |
| `glitchPink` / `glitchCyan` / `glitchDark` | `#DD77BB` / `#72D0FA` / `#361B39` | scanlines across a glitch |
| `corruptOutline` | `#40222222` | shadow under the corrupted text — `textDark` at 25%, and the one key Qt reads as `#AARRGGBB` |
| `glitchRgbSplit` | `true` | turn off if RGB-split misbehaves on your hardware |

`theme.conf` is **generated**, not written: `nix/theme-conf.nix` takes the colours from [**ddlc-palette**](https://github.com/rokokol/ddlc-palette), which reads them off [ddlc.moe](https://ddlc.moe/) (the dot grid is that site's own 200×200 background tile, down to the radius), and adds the keys the palette has no opinion about. The result is committed, so installing is still a `cp` on a machine without Nix

To change a colour, change the palette and run `nix run .#write-theme-conf`. CI regenerates the file and diffs it against the committed one, so a hand-edit fails the build rather than quietly forking the palette

On NixOS, set them as options instead of editing the file — the module rebuilds the theme with them merged into `theme.conf`:

```nix
ddlc.sddm.settings = {
  font = "Comfortaa";
  dotColor = "#E8D5FF";
  glitchRgbSplit = false;
};
```

## Preview without logging out

```sh
nix run github:rokokol/ddlc-sddm-theme#preview
```

That opens the greeter in a window in `--test-mode` against the built theme. Or by hand on any distribution:

```sh
env -u QML2_IMPORT_PATH -u QML_IMPORT_PATH -u QT_PLUGIN_PATH \
  sddm-greeter-qt6 --test-mode --theme ./theme
```

Unsetting those three matters: the QML and plugin paths of your running session shadow the greeter's own Qt and it simply does not start

Test-mode has no SDDM daemon, so a real `loginFailed` never arrives — **press F8** to fake a wrong password. Three presses reach the easter egg

## Tests

```sh
nix flake check
```

There is no behaviour suite here — the theme is QML the greeter runs, and nothing short of a greeter can run it. What is checked is everything around it: `theme.conf` is still what the palette renders, the theme directory carries every file the QML names (it has to stay copy-installable), the prebuilt cursors are whole and none of their symlinks dangles, the NixOS module is evaluated twice — against option stubs, with the theme on and off, and then inside a real nixpkgs module set, because a stub accepts any value while the real one has to turn it into `sddm.conf` and refuses what it cannot write — and `tests/installer.sh` covers the installer's own contract: manifest, per-component sweep, selective uninstall, staging, the refusal path

`tests/distro.sh <distro>` (needs docker or podman) runs the install cycle inside a real `debian`, `ubuntu`, `arch` or `fedora` container: preflight, its printed guidance run verbatim, install, selective uninstall, uninstall. The smoke is deliberately Qt-less — no container runs a greeter — so it asserts the files and the INI shape SDDM parses. In CI that is the four distro badges — on push, weekly against `:latest`, never on pull requests

A weekly workflow re-renders against the palette's HEAD rather than the lock and opens a pull request when they part ways, so a colour cannot move upstream and quietly leave this behind

## Layout

```
theme/          Main.qml, theme.conf, metadata.desktop, components/, assets/, fonts/
                — self-contained, copy it anywhere
cursors/        the prebuilt XCursor theme, its source frames and the script
                that regenerates one from the other
nix/            theme.nix, cursors.nix, module.nix
install.sh      for systems without Nix; VERSION is the one source of version
completions/    tab completion for install.sh, sourced from the checkout
check-sh.sh     vendored from bash-best-practices, holds install.sh's help
                and completions to its parser
tests/          installer.sh (sandboxed), distro.sh (containers)
                — the installer's contract only; the theme itself has no suite
```

QML file names are CamelCase because in QML the file name *is* the type name
