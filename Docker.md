# Pull image from Org Docker registry into local and see if it runs
- `docker pull <artificatoryhost>/<jfrog docker image path>`
- `docker container run -e JAVA_OPTS="-Dspring.profiles.active=local" -p 8080:8080 <imgId>`

# (@a.1) Inspect docker folder str (even if normal run fails), to just open sh(ell)
- `docker container run -it <img id> sh `

# Copy docker file system to local for inspection, while container has been started with (@a.1)
- `docker cp <imageid>:/<docker folder path to copy> -space- c:\U`

# Auto cleanup after container exits
- --rm flag to be used when starting up the container