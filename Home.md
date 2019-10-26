# Intro To Rhythm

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