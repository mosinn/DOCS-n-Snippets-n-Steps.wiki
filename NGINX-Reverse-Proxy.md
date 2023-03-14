# Use NGINX reverse proxy, even locally to bypass installing CERTS for local Spring Boot Repos, which HIT some E2E hosted https endpoints
* Install NGINX directly on Mac or Windows
* Create a custom conf file to SKIP HTTPS validation, like POSTMAN does for same HTTPS endpoints
* Copy the conf file to some ~/u/nginx user folder folder
* Also copy the mime.types to same folder else the nginx command gives file not found error, to the same folder where you want custom conf file to be read from using -c flag
* Keep daemon off either in conf file , or via command line, to allow easy kill of nginx whne started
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



