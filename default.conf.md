
server {
        listen      80 ;
        server_name  yangsikdang.ml www.yangsikdang.ml;


       # return 301 $scheme://yangsikdang.ml$request_uri;

        rewrite ^(.*) https://yangsikdang.ml$1 permanent;
        # https로 리다이렉트 설정

       # location / {
       #     root   /home/ubuntu/client/deploy;
       #     index  index.html index.htm;
       # }
    }


server {
   # listen 80 default_server;
   # listen [::]:80 default_server;
    listen 443 ssl;
    server_name  yangsikdang.ml www.yangsikdang.ml;

    access_log /home/ubuntu/client/server_logs/host.access.log main;

    location / {
#        root   /home/ubuntu/client/deploy;
#        index  index.html index.htm;
        proxy_set_header HOST $host;
        proxy_pass http://127.0.0.1:3000;
        #proxy_redirect off;
        proxy_buffering off;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
       # try_files $uri /index.html;
       # add_header X-Frame-Options SAMEORIGIN;
       # add_header X-Content-Type-Options nosniff;
       # add_header X-XSS-Protection "1; mode=block";
       # add_header Strict-Transport-Security "max-age=31536000; includeSubdomains;";
    }

    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    server_tokens off;

    ssl  on;
    ssl_certificate_key  /etc/letsencrypt/live/yangsikdang.ml/privkey.pem;
    ssl_certificate  /etc/letsencrypt/live/yangsikdang.ml/fullchain.pem;
    ssl_session_timeout  5m;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE
    ssl_ciphers 'EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4:@STRENGTH';
    ssl_prefer_server_ciphers   on;

    location ~ /\.ht {
        deny  all;
    }

}