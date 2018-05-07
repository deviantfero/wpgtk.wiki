`wpgtk` loads it's configuration from `$HOME/.config/wpg/wpg.conf` this are the default values
the `keywords` section is explained [here](https://github.com/deviantfero/wpgtk/wiki/Custom-Keywords).

```python
[wpgtk]
openbox = true             # reload openbox after colorscheme change
gtk = true                 # reload gtk after colorscheme change
active = 0                 # color to grab as base for COLORACT and COLORIN
tint2 = true               # reload tint2 after colorscheme change
light_theme = false        # use a light colorscheme instead
editor = urxvt -e vim      # command to edit .base files with in GUI
execute_cmd = false        # execute a command after colorscheme set or not
command = urxvt -e echo hi # what command to execute after colorscheme set
set_wallpaper = true       # weather to set wallpaper or not

[keywords]
```

To adjust your settings you can either edit the file directly or use the `Options` tab
in `wpg` GUI mode, an advantage to doing this is that you can change the settings without
actually saving theme for a one-time configuration.

<p align="center">
  <img src="https://i.imgur.com/MwoWhEp.png" alt="config-tab"/>
</p>