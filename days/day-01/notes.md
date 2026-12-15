# Docker Image Optimization -- Claims Desk

## 1. Image size comparison

After optimizing the Dockerfile, the image became much smaller.

  Image                   Disk usage   Content size
  --------------------- ------------ --------------
  `claim-desk:before`        1.75 GB         456 MB
  `claim-desk:day1`           269 MB        64.6 MB

-   **Disk usage reduction:** approximately 84.6%
-   **Content size reduction:** approximately 85.8%

The optimized image is significantly smaller, which helps reduce storage
usage and makes image transfer and deployment faster.

## 2. Optimizations applied

### Multi-stage image building

The Dockerfile uses two stages:

-   **Builder stage:** creates a Python virtual environment and installs
    the dependencies.
-   **Runtime stage:** starts from a clean slim image and copies only
    the virtual environment and required application files from the
    builder.

This keeps build-related files and unnecessary content out of the final
runtime image.

### Slim base image

Changed from the full `python:3.12` image to `python:3.12-slim`. The
slim image contains fewer preinstalled packages, reducing the base image
size.

### Non-root user

Created an application user with UID/GID `10001` and switched to it
using `USER appuser`. The application therefore runs without root
privileges, reducing the impact of a possible security issue.

### Docker layer caching

Copied `requirements.txt` and installed dependencies before copying the
application code. Docker can reuse the dependency-installation layer
when only application source files change, provided the requirements
file and earlier build steps remain unchanged. This can make rebuilds
faster.

### Other improvements

-   `PYTHONDONTWRITEBYTECODE=1` prevents Python from writing `.pyc`
    files.
-   `PYTHONUNBUFFERED=1` sends Python output directly to the logs.
-   `--no-cache-dir` avoids retaining pip's download cache in the image.
-   Added a `HEALTHCHECK` to check the application's `/health` endpoint.
-   Used `COPY --chown` so copied application files belong to the
    non-root user.

## 3. Commands used to build the image

Run these commands from the directory containing the Dockerfile:

``` bash
# Build the optimized image
docker build -t claim-desk:day1 .

# List images and compare their sizes
docker images

# Run the container locally (optional)
docker run -d --name claim-desk -p 8000:8000 claim-desk:day1

# Check running containers
docker ps
```

## 4. Push the image to Docker Hub

Replace `<dockerhub-username>` with your Docker Hub username.

``` bash
# Sign in to Docker Hub
docker login

# Tag the local image with the Docker Hub repository name
docker tag claim-desk:day1 karthikdev65/claims-desk:day1

# Push the image
docker push karthikdev65/claim-desk:day1
```

After pushing, open Docker Hub and check that the `claims-desk`
repository contains the `day1` tag.

## 5. Result

The optimized Dockerfile uses a slim Python base image, multi-stage
building, a non-root runtime user and Docker layer caching. The image
size dropped from **1.75 GB to 269 MB disk usage**, making it more
lightweight and suitable for deployment.
