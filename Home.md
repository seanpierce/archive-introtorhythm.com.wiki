# Intro To Rhythm

## Stack

| Name    | Technology |
|:--------|:-----------|
| Server     | Ubuntu 16.04.5 x64    |
| Web Server | Nginx                 |
| Back End   | Python/ Django 2.2.10 |
| Front End  | Vue 2.6.11            |
| Database   | SQLite3               |

## Icecast2

| Action  | Command |
|:--------|:--------|
| Start   | `sudo systemctl start icecast2`   |
| Stop    | `sudo systemctl stop icecast2`    |
| Restart | `sudo systemctl restart icecast2` |

#### Directories

| Name          | Location                |
|:--------------|:------------------------|
| Config/Home   | /etc/icecast2           |
| Web Root      | /usr/share/icecast2/web |

-----

## ezstream

| Action | Command |
|:-------|:--------|
| Start | `ezstream -c path/to/configuration.xml` |
| Stop  | _find PID_ `ps ax \| grep ezstream` _kill process_ `kill -9 {PID}` |

#### Directories

| Name            | Location                |
|:----------------|:------------------------|
| Playlist Dirs   | ~/ezstream              |

-----

## nginx/ gunicorn

| Action           | Command                         |
|:-----------------|:--------------------------------|
| Restart nginx    | `sudo systemctl start nginx`    |
| Restart gunicorn | `sudo systemctl start gunicorn` |
| Restart pm2 (node) | `sudo systemctl restart pm2-[username]` |