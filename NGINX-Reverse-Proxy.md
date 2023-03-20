# Use NGINX reverse proxy, even locally to bypass installing CERTS for local Spring Boot Repos, which HIT some E2E hosted https endpoints
* Install NGINX directly on Mac or Windows
* Create a custom conf file to SKIP HTTPS validation, like POSTMAN does for same HTTPS endpoints
* Copy the conf file to some ~/u/nginx user folder folder
* Also copy the mime.types to same folder else the nginx command gives file not found error, to the same folder where you want custom conf file to be read from using -c flag
* Keep daemon off either in conf file , or via command line, to allow easy kill of nginx when started
* Avoid starting as service, rather no-daemon and foreground seems is better
* Some relevant MAC > Brew install locations to locate and edit original conf files are : 
* > /usr/local/etc/nginx/nginx.conf

* > /usr/local/etc/nginx

* > /usr/local/opt/nginx

* > /usr/local/Cellar/nginx/
* Foreground mode, with custom conf file location, provided the `mime.types` file is also kept parallel to custom conf file:
* > `nginx -g 'daemon off;' -c /Users/<<username>>/u/nginx/nginx.conf`
* If original request passes via an API gateway which injects or renames some header, we can use the `proxy_set_header` e.g.
 ```
   location / 
   { ... 
     proxy_set_header x-ibm-client-id xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx; 
     ...
   }
 ```
* Sample conf file with `monitored localhost PORT 6080` which Spring app uses and `proxy LOCATION to which NGINX delegates`:
```

#user  nobody;
worker_processes  1;
#daemon off;


#error_log  logs/error.log debug;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    
    # Custom Log location
    access_log  /Users/<<user>>/u/nginx/logs/host.access.log;
    error_log  /Users/<<user>>/u/nginx/logs/error.log debug;

    include       mime.types;
    default_type  application/octet-stream;

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log debug;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;

    server {
        listen       6080;
        #server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log;
        #error_log  logs/error.log debug;

        ignore_invalid_headers on;

        location / {
            # Below works with location <</>> AND non-mesh POSTMAN: <<http://localhost:6081/who/rdm-services/account/de-users?acctNumber=837436914&acctSysCode=CMM&bsbCode=012003&deType=Credits>>
            proxy_pass https://apisit.corp.dev.<<ORG>>;
            #proxy_pass https://irdc.sit.api-mesh.dev.<<ORG>>;
            # Below causes weird 404;
            #proxy_set_header Host $host;
            #proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header x-ibm-client-id ae07e943-3751-4a0b-876f-517f7ff0093a;
            #proxy_ssl_verify off;
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}
    include servers/*;
}

```



