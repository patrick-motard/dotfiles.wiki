## Aliases

All aliases are currently listed in `~/.zshrc`. This list is not comprehensive.

| alias      | Description                                                                                                              |
|------------|--------------------------------------------------------------------------------------------------------------------------|
| alias      | lists all aliases in your terminal                                                                                       |
| setup-edit | Run this command if you would like to edit the install(dotfiles installer). (i.e. you want to install new packages)      |
| tools      | cd to ~/.local/bin/tools directory in terminal                                                                           |
| sz         | source ~/.zshrc                                                                                                          |
| ez         | edit ~/.zshrc                                                                                                            |
| xrl        | reload changes to ~/.Xresources                                                                                          |
| bgf        | If you're in virtualbox and your desktop background is jank, this fixes it temporarily. I'm working on a better solution |
| kl         | kubectl                                                                                                                  |

## Tool Commands
Tools are scripts included as part of this repo that are used either in config files (like polybar & i3), or you can use directly.
Tools are located in `~/.local/bin/tools` & `~/.local/bin/setup`

| Action            | Command       | Location      | Description                                                                                                      |
|-------------------|---------------|---------------|------------------------------------------------------------------------------------------------------------------|
| update pacman/aur | update        | setup/update  | updates pacman and aur packages (there is an indicator in polybar that shows you if there are updates available) |
| install dotfiles  | setup-install | setup/install | installs everything included in this repository, see setup instructions for more context                         |
| take screenshot   | screenshot    |               | Places screenshot with data+time in `~/Dropbox/Screenshots/{YEAR}`, pass `-h` flag for additional options.       |

## Rofi Commands

| Action           | Command                 | Type           | Description                                                                |
|------------------|-------------------------|----------------|----------------------------------------------------------------------------|
| open rofi        | alt+d                   | key combo      | Opens rofi                                                                 |
| rofi switch view | alt+n/p (next/previous) | rofi key combo | Switches between views in rofi when rofi is open. Views: run, ssh, windows |


## Spacemacs

| Mode | Action                   | Command         | Description                                                                 |
|------|--------------------------|-----------------|-----------------------------------------------------------------------------|
| *    | open `.spacemacs`        | `SPC f e d`     | *spacemacs/find-dotfile* : opens `.spacemacs` in buffer                     |
|      | reload `.spacemacs`      | `SPC f e R`     | *dotspacemacs/sync-configuration-files* : reloads .spacemacs config changes |
|      | view major mode commands | `,`             | major mode leader key (quickest way to issue a major mode command)          |
| Org  | toggle TODO              | `t`             | toggle TODO item between TODO & DONE state in .org file                     |
|      | insert TODO              | `alt-shift-RET` | insert new TODO in .org file                                                |


## Termite

using oh-my-zsh [vi_mode](https://github.com/robbyrussell/oh-my-zsh/tree/master/plugins/vi-mode) plugin:

"fd" escape insert mode

"/" vi-history-search-backward

"?" vi-history-search-forward

"n" vi-repeat-search

"N" vi-rev-repeat-search

"lk" accept auto-suggestion



## Other 3rd Party Commands

| Tool      | Command      | Description                                                                                                             |
|-----------|--------------|-------------------------------------------------------------------------------------------------------------------------|
| xbindkeys | xbindkeys -k | Uses xbindkeys to output key code of pressed key or mouse button. Useful for mapping key codes to commands in i3 config |

