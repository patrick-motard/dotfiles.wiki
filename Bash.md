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
### List Available Colors

In your terminal:

```
colorize -h 
    # Reset
    Nocolor='\033[0m'       # Text Reset

    # Regular Colors
    Black='\033[0;30m'        # Black
    Red='\033[0;31m'          # Red
    Green='\033[0;32m'        # Green
    Yellow='\033[0;33m'       # Yellow
    Blue='\033[0;34m'         # Blue
    Purple='\033[0;35m'       # Purple
    Cyan='\033[0;36m'         # Cyan
    White='\033[0;37m'        # White

    # Bold
    BBlack='\033[1;30m'       # Black
    BRed='\033[1;31m'         # Red
    BGreen='\033[1;32m'       # Green
    BYellow='\033[1;33m'      # Yellow
    BBlue='\033[1;34m'        # Blue
    BPurple='\033[1;35m'      # Purple
    BCyan='\033[1;36m'        # Cyan
    BWhite='\033[1;37m'       # White

    # Underline
    UBlack='\033[4;30m'       # Black
    URed='\033[4;31m'         # Red
    UGreen='\033[4;32m'       # Green
    UYellow='\033[4;33m'      # Yellow
    UBlue='\033[4;34m'        # Blue
    UPurple='\033[4;35m'      # Purple
    UCyan='\033[4;36m'        # Cyan
    UWhite='\033[4;37m'       # White

    # Background
    On_Black='\033[40m'       # Black
```