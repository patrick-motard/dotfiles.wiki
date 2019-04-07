Info dump for all things related to cron jobs.

## General

[how to import & export cron jobs](https://askubuntu.com/questions/216692/where-is-the-user-crontab-stored)


## Debugging chron jobs

add "2>&1 |logger" to end of script: 

`* * * * * echo "test message" 2>&1 |logger`

then view the output:
`sudo systemctl status fcron`

more info [here](https://www.allcloud.io/how-to/how-to-debug-cron-jobs/)

