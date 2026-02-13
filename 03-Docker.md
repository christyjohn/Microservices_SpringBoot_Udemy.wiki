### Docker Commands ###

1. **Build Docker image**

`docker build . -t <docker account username>/<image name>:<tag>`

eg: `docker build . -t chrystejon/accounts:latest`

2. **List all images**

`docker images`

3. **Inspect image**

`docker inspect image <image_id>`

4. **Run a Docker container from an image**

`docker run -p 8080:8080 <docker account username>/<image name>:<tag>`

eg: `docker run -p 8080:8080 chrystejon/accounts:latest`

Note: **Add -d to run in detached mode**

eg: `docker run -d -p 8080:8080 chrystejon/accounts:latest`