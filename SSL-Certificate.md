# SSL Certificate

The site is secured using [Let's Encrypt's](https://letsencrypt.org/) [Certbot](https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/) using the following commands.

```shell
# add certbot repo
sudo add-apt-repository ppa:certbot/certbot

sudo apt-get update

# install the certbot
sudo apt-get install python-certbot-nginx

# obtain cert
sudo certbot --nginx -d example.com
```