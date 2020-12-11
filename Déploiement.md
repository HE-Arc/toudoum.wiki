Le déploiement est disponible sur le domaine [https://toudoum.srvz-webapp.he-arc.ch](https://toudoum.srvz-webapp.he-arc.ch).

**Caractéristiques**  

| Propriété | Valeur |
| --------- | ------ |
| OS        | Linux  |
| Serveur web | Nginx |

**Configuration du serveur**  

Le serveur met à dispositions deux produits : 

- Web App Front (VueJS) sur `/var/www/app/toudoum/toudoum`
- Back End (Laravel) sur `/var/www/app/toudoum/toudoum-api`

Le routage interne est défini dans le fichier de configuration `nginx.conf` de la manière suivante :

```sh
# Nginx configuration
# -------------------
# vim: set ft=nginx:
#

map $http_upgrade $connection_upgrade {
    default Upgrade;
    ''      close;
}

# Lavarel Echo
upstream echo {
    server localhost:6001 fail_timeout=0;
}


server {
    listen 80;
    listen 443 ssl;
    server_name _;

    # ...

    root /var/www/app/toudoum/toudoum-api/public;
    index index.php index.html index.htm;

    # location for vue app 
    location / {
        root /var/www/app/toudoum/toudoum/dist/;
        try_files $uri $uri/ /index.html;
    }

    # location for laravel api
    location /api {
        try_files $uri /index.php$is_args$args;
    }

    # ...
}

```