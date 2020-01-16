# Show Scheduler

The [introtorhythm_scheduler application](https://github.com/seanpierce/introtorhythm_scheduler) is a project that automates ezstream processes allowing for the ability to upload and stream files on a schedule. The process is executed by a cron job which lives on the Ubuntu server on which the main application is hosted. The cron expression can be created or edited by executing `crontab -e` on the server. The output should look like this:

```
# Edit this file to introduce tasks to be run by cron.
#
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
#
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').#
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
#
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
#
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command
0 * * * * python /home/[user]/scheduler/
```

Note the final line, `0 * * * * python /home/[user]/scheduler/` - this is the actual cron expression. This expression evaluates to run at minute 0 for each hour of the day, for each day of the month, for every month of the year, on every day of the week. This will then execute the command which follows the expression, in this case, it's executing a python script located at `/home/[user]/scheduler/`.