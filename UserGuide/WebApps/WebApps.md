# Hosting Web Apps on DataHub

The Federal Science DataHub allows you to host web applications on the platform. This guide will walk you through the process of developing, building, and deploying web applications on the DataHub.

> **Note:** This feature is intended for internal, experimental use by your workspace users only. Web apps are only accessible to your DataHub workspace users and only within the GC network.

## Prerequisites

**Image of Your Application**

Your web application runs as a single container, from one container image. Before you can host it on the DataHub, you will need to build your application into a container image with Docker and publish the image to a container registry, such as GitHub Container Registry (`ghcr.io`), Docker Hub, Azure Container Registry or Quay. Docker is a platform for developing, shipping, and running applications in containers. Containers allow a developer to package up an application with all of the parts it needs, such as libraries and other dependencies, and ship it all out as one package.

To build and publish your image, we recommend using GitHub Actions, so that a new image is published on every push. To start, create a folder called `.github` inside your repo. Then, add a folder called `workflows` inside the `.github` folder. You can now create a `.yml` file (for example, `build-image.yml`) inside that folder to define the GitHub Actions workflow.

A sample GitHub Actions workflow to build and push a Docker image to a container registry is [available here](https://github.com/Sean-Stilwell/sample-dashapp/blob/master/.github/workflows/build-dash-app.yml). You will need to update the image name to match your desired image name.

> **Note:** Do not push sensitive information, such as your GitHub token, to your repository. GitHub Actions can retrieve many secrets automatically, such as the `GITHUB_TOKEN` secret. You can also create your own secrets in the repository settings and use them in your workflows to avoid exposing sensitive information.

If you are unfamiliar with Docker or GitHub Actions, you can contact the DataHub support team for assistance in creating a Docker image of your application.

**App Service in Your Workspace**

To host web applications on the DataHub, you will need to have an App Service in your workspace. You can provision an App Service in the toolbox of your workspace.

## Deploying Your Application

**Single container only**

Your web application runs as one container, from one image. Docker Compose files are not supported. If your application needs several services, such as a web server and a database, build the web server into one image and use the other tools of your workspace for the rest, for example the workspace's PostgreSQL database.

> **Note:** Web applications that were configured with a Docker Compose file before keep running. The web application page shows them as **Docker Compose (configure again)**. To redeploy one of them, configure it again with a container image.

**Configure Your Web Application**

To deploy your application on the DataHub, you will need to configure the App Service in your workspace. Navigate to the web application page of your workspace and click `Configure`.

![Accessing app service configuration menu](/api/docs/UserGuide/WebApps/configure.png)

In the configuration form, you will need to provide the following information:

* **Container image**: The image to run, without `https://`, for example `ghcr.io/my-org/my-app:latest`. Include the registry for images that are not on Docker Hub.
* **Container port**: The port your application listens on inside the container. The default is 80.
* **Image access**: Check **The image is in a private registry** if the registry needs credentials to pull the image. See **Images in a private registry** below.

Click `Next` to review your input, then click `Save`. Saving the configuration overwrites the current configuration and restarts your web application. It can take several minutes before your changes are applied.

**Images in a private registry**

For an image in a private registry, check **The image is in a private registry** and enter:

* **Registry username**: The username for your registry.
* **Registry password or access token**: A password or access token that can pull the image. Read-only access is enough.

The credentials are stored in your workspace Key Vault as the environment variables `DOCKER_REGISTRY_SERVER_USERNAME` and `DOCKER_REGISTRY_SERVER_PASSWORD`. When you configure the web application again, leave the fields blank to keep the saved values. You can also update them in the environment variables table on the web application page, then restart your web application.

Examples of credentials for common registries:

* **GitHub Container Registry (`ghcr.io`)**: your GitHub username and a personal access token (classic) with the `read:packages` scope.
* **Azure Container Registry**: a token or service principal with pull access to the repository.
* **Quay**: a robot account with read access to the repository.

**Deploy a New Version of Your Image**

To deploy a new version of your image with the same tag (for example `latest`), click `Redeploy` on the web application page. The web application pulls the image again and restarts.

## Environment Variables

Set the settings and secrets of your application in the environment variables table on the web application page, not in the image. Click `Manage environment variables` to add a variable, or select an existing one to change its value.

Environment variables are stored in your workspace Key Vault and are made available to your web application as operating system environment variables. After you add or change a variable, restart your web application with the `Restart` button to apply the change.

> **Note:** Your workspace storage is mounted in the container at `/datahub-blob` and `/datahub-fs`.

## Accessing Your Application

Once your application is deployed on the DataHub, you can start the service to access your web application. You can do this by navigating to the web application page of your workspace and clicking `Start`.

Once the service is started, you can access your web application by clicking `Access web app` on the web application page.

![Accessing the proxy URL for your web application](/api/docs/UserGuide/WebApps/access.png)

> **Note:** After starting the service, it may take a few minutes for the application to be accessible via the proxy URL. If you encounter any issues, see [Troubleshooting](/UserGuide/WebApps/Troubleshooting.md) or reach out to the DataHub support team for assistance.

**URL rewriting**

The DataHub proxy changes the addresses of your website. Most websites work with this change automatically. Some tools, such as Python Dash, have their own address settings. For these tools, turn off **Enable URL rewriting** in the quick settings of the web application page, and set the proxy address as the base URL in the tool.

## Demo Applications

The DataHub team has created a few demo applications to help you get started with hosting web applications on the platform. These repositories include the Dockerfile used to build the image of the application.

These applications are available on GitHub:

* [Django (Python)](https://github.com/ssc-sp/datahub-demos/tree/main/docker/django-app)
* [Dash (Python)](https://github.com/Sean-Stilwell/sample-dashapp)

Build the image from the Dockerfile, publish it to a container registry, then configure your web application with the image. Docker Compose files in these repositories can still be used to run the application on your own computer, but not on the DataHub.

## Getting Support

If you are unfamiliar with Docker or need help deploying your web application on the DataHub, please reach out to the DataHub support team for assistance. We are here to help you get started with hosting web applications on the platform.
