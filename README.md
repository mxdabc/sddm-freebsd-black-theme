### About
Simple SDDM theme inspired on the FBSD SLiM theme.

### Preview!
![SDDM FreeBSD Black Theme](src/screenshot.png)

### Requirements

- SDDM built against Qt6. The theme declares `QtVersion=6` in
  `metadata.desktop`, so SDDM launches `sddm-greeter-qt6`. With older
  SDDM installations that only provide `sddm-greeter`, the daemon reports
  `requires missing "/usr/local/bin/sddm-greeter". Using fallback theme.`
  and ignores the theme — update `x11/sddm` in that case.
- The [Montserrat](https://fonts.google.com/specimen/Montserrat) font, if
  you keep the default configuration (FreeBSD: `pkg install montserrat`).

### Installation
```shell
git clone https://github.com/mxdabc/sddm-freebsd-black-theme.git
cp -R sddm-freebsd-black-theme/src /usr/local/share/sddm/themes/sddm-freebsd-black-theme
```

- Open up `/usr/local/etc/sddm.conf` file and set
  `sddm-freebsd-black-theme` as your current theme.

```shell
[Theme]
# Current theme name
Current=sddm-freebsd-black-theme
```

### Configuration
- Edit `/usr/local/share/sddm/themes/sddm-freebsd-black-theme/theme.conf`.

```shell
[General]
# Relative names are resolved against the theme directory.
background=background.png

# Used when the background above fails to load. Leave empty to disable.
defaultBackground=background.png

# Font family installed on the system.
displayFont="Montserrat"
```

- To change the font, install the family on the system and set
  `displayFont` to its name:

```shell
displayFont="DejaVu Sans"
```
