## Table of Contents

- **[Requirements](#requirements)**
    - [Dependencies](#dependencies)
- **[Installation](#installation)**
    - [Pip](#pip)
    - [Official Packages](#official-packages)
    - [Git](#git)
    - [Themes](#themes)


## Requirements

### Dependencies
* python 3.5+
* feh, or any other wallpaper setting software
* python-gobject
* python-imaging
* Pillow (python)
* xsltproc
* pywal

## Installation

### Pip
```c
sudo pip3 install wpgtk
```
### Official Packages
Available via the `wpgtk-git` package via the AUR.

### Git
```
git clone https://github.com/deviantfero/wpgtk
cd wpgtk
sudo pip install .
```

### Themes
`wpgtk` works with every text file you can give to it, but to make the process easier
a script is included that will let you install default templates for most common software
this script is called `wpg-install.sh`, and it's available after the installation of `wpgtk`

```
  echo "Usage :  wpg-install.sh [options] [--]

  Options:
  -h   Display this message
  -v   Display script version
  -o   Install openbox themes
  -t   Install tint2 theme
  -g   Install gtk theme
  -i   Install icon-set
  -r   Install rofi theme
  -I   Install i3 theme
  -p   Install polybar theme
  ```
You can combine flags in this script to install several themes at the same time, these themes will be installed in their respective folders, and will work with `wpg` without any modifications, your original config files will be backed up as `filename.bak`.
