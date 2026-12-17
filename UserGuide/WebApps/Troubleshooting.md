# Recommended Web Applications on FSDH

## Application does not start on cloud

- Make sure the application is listening on the right port
  - The application must listen on the **Container port** set when you configured the web application (80 by default)
  - Inside the docker application, ensure that the address listening is "0.0.0.0" and not "127.0.0.1". The loopback adapter will not be captured by docker port redirection.
- The web application runs a single container. Docker Compose files are not supported: build the application into one image and configure the web application with that image.

## Image in a private registry does not start

- Check the registry credentials in the environment variables table of the web application page: `DOCKER_REGISTRY_SERVER_USERNAME` and `DOCKER_REGISTRY_SERVER_PASSWORD`. The password or access token must be able to pull the image, and must not be expired.
- After you correct the credentials, restart the web application, then open it with `Access web app`. After a failed image pull, the image is pulled again only when the web application receives a request.

## Environment variable changes are not applied

- Restart the web application with the `Restart` button after you add or change an environment variable.
