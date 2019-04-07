## Sending notifications to desktop

Dotfiles uses notification daemon called [Dunst](https://github.com/dunst-project/dunst).
Send notifications to the desktop using `dunstify` or `notify-send`

#### Getting Help

For help using these, in your terminal:

```
dunstify --help
notify-send --help
man dunst
```

#### Customise & Reload

Edit: `~/.config/dunst/dunstrc`

Reload: `killall dunst && notify-send foo`

Customize Dunst notifications via it's config file `~/.configs/dunst/dunstrc`

