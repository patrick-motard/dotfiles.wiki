## Colorized Output

![colorized-output](https://i.imgur.com/oj6nHwX.png)

You can output colorized lines in your bash scripts easily by using the [Colorize Tool](https://github.com/patrick-motard/dotfiles/blob/master/.local/bin/tools/colorize).

### Setup
Your scripts need to know where colorized is located.
In order to do this, I add the following to my `~/.zshrc`:

```
export TOOLS="$HOME/.local/bin/tools"
```
### Usage
In your bash script:
```
# import Colorize
source $TOOLS/colorize

# use Colorize
color $Green "This message will be green!"
color $Red "And this one will be red!"
```
