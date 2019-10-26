# nginx

```config
server {
    listen 443 ssl;

    client_max_body_size 200M;
    server_name introtorhythm.com;

    ssl_certificate /etc/nginx/ssl/introtorhythm_com.crt;
    ssl_certificate_key /etc/nginx/ssl/introtorhythm.key;

    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;
    ssl_ciphers 'EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH';


    location = /favicon.ico { access_log off; log_not_found off; }

    location /static/ {
       alias /home/seanpierce/django-apps/introtorhythm.com/static/;
       expires modified +1w;
    }

    location /assets/ {
       alias /home/seanpierce/django-apps/introtorhythm.com/static/;
       expires modified +1w;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/seanpierce/django-apps/introtorhythm.com/introtorhythm.sock;
    }

    location /stream {
        proxy_pass         http://127.0.0.1:8000/stream;
        proxy_redirect     off;
        proxy_set_header   Host             $host;
        proxy_set_header   X-Real-IP        $remote_addr;
        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
    }

    location /stream/status {
        proxy_pass         http://127.0.0.1:8000/status-json.xsl;
        proxy_redirect     off;
        proxy_set_header   Host             $host;
        proxy_set_header   X-Real-IP        $remote_addr;
        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
    }

    location /test {
        proxy_pass         http://127.0.0.1:8000/test.ogv;
        proxy_redirect     off;
        proxy_set_header   Host             $host;
        proxy_set_header   X-Real-IP        $remote_addr;
        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
    }
}

# redirect http to https here
server {
    listen                          80;
    listen                          [::]:80;
    server_name                     introtorhythm.com;
    return                          301 https://$server_name$request_uri;
}
```

# ezstream

```xml
<ezstream>
    <url>http://introtorhythm.com:8000/ezstream</url>
    <sourcepassword>********</sourcepassword>
    <format>MP3</format>
    <filename>playlist/playlist.m3u</filename>
    <svrinfoname>Intro To Rhythm</svrinfoname>
    <svrinfourl>https://introtorhythm.com/live</svrinfourl>
    <svrinfogenre>Experimental</svrinfogenre>
    <svrinfodescription>ITR is a free-form mix series and live audio-streaming station.</svrinfodescription>
    <svrinfobitrate>16</svrinfobitrate>
    <svrinfochannels>1</svrinfochannels>
    <svrinfosamplerate>22050</svrinfosamplerate>
    <svrinfopublic>1</svrinfopublic>
    <shuffle>1</shuffle>
</ezstream>
```