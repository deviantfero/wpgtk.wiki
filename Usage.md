## General Usage

`wpg` uses [pywal](https://github.com/dylanaraps/pywal) as it's colorscheme
generator, but builds upon it with a UI and other features, such as the abilty 
to mix and edit the colorschemes generated and save them with their respective
wallpapers.

In short, `wpg` is a colorscheme manager with a template system attached which
let's you create templates from any textfile and will replace keywords on it on
the fly, allowing for great styling and theming possibilities.

For almost every action there's two ways to execute it, via CLI and via GUI, both
ways will be presented in this basic howto's

![main-screen](https://i.imgur.com/jQcZTdc.png)

```
usage: wpg [-h] [-s [S [S ...]]] [-r] [-m] [-a [A [A ...]]] [-l] [--version]
           [-d [D [D ...]]] [-c] [-e [E [E ...]]] [-z [Z [Z ...]]] [-t] [-v]
           [-x] [-y [Y [Y ...]]]

optional arguments:
  -h, --help      show this help message and exit
  -s [S [S ...]]  set the wallpaper and colorscheme, apply changes system-wide
  -r              restore the wallpaper and colorscheme
  -m              pick a random wallpaper and set it
  -a [A [A ...]]  add images to the wallpaper folder and generate colorschemes
  -l              see which wallpapers are available
  --version       print the current version
  -d [D [D ...]]  delete the wallpaper(s) from wallpaper folder
  -c              shows the current wallpaper
  -e [E [E ...]]  auto adjusts the given colorscheme(s)
  -z [Z [Z ...]]  shuffles the given colorscheme(s)
  -t              send color sequences to all terminals VTE true
  -v              (deprecated) use VTE sequences to generate and set themes
  -x              add, remove and list templates instead of themes
  -y [Y [Y ...]]  add an existent basefile template [config, basefile]
```

### Creating Themes
#### CLI
```
wpg -a ~/path/to/image.jpg
```
#### GTK UI
![add](https://i.imgur.com/CgHNXgL.png)
Click on the add button on the main screen and navigate to your image.