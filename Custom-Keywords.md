This feature allows a user to define their own keywords to replace in
their `.base` files, in your configuration file under `$HOME/.config/wpg/wpg.conf`
this custom keywords take precedence over `wpgtk`'s default keywords
so if there's any one keyword you want to override, here's how:


```
[wpgtk]
openbox = true
gtk = true
active = 0
tint2 = true
light_theme = false
editor = urxvt -e vim
execute_cmd = false
command = urxvt -e echo hi

[keywords]
COLORCUSTOM = myvalue
font01 = Times new Roman
font02 = Comic Sans
COLORIN = <COLOR9> # let's pretend I don't like the inactive color
```


Now, to add new keywords you can do it via the config file as pictured above, or
via the GUI, in the `Keywords` tab, again as with configuration an advantage of 
doing this in the GUI is that you can actually add keywords without saving so that
they're one use only.

You can now place these keywords in any `.base` files surrounded by `<>` and they will be replaced by the
value on the right when the colorscheme is applied, this allows for things like
unified fonts across various configuration files and other amazing things.

<p align="center">
  <img src="https://i.imgur.com/XmmKN61.png" alt="keyword-tab"/>
</p>

A tipical base file with custom keywords (in this examples we use the ones defined above)
will look like this

```
background-color: <COLORCUSTOM>
bar-font: <font01>
task-font: <font02>
```

