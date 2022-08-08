> **Note.**
> This section will be a documentation as a part of the an activity of three points module 9.

## Introduction

A container is lightweight software packages that contain all the dependencies required to execute the contained software application. These dependencies include things like system libraries, external third-party code packages, and other operating system level applications.

## Documentation

We make sure the app is up to date and up to date with its dependencies.

### Setup
> **Note.**
> This project use [doppler](https://www.doppler.com/) as service of container environment variables. So, you can add your variables to exec this proyect.

For the correct launch of this project, we can create a `.env` file to root of project.

The next list, expose a simple list of this variables:

| NAME            | VALUE                                |
|-----------------|--------------------------------------|
| DB_URL          | file:./dev.db                        |
| DOMAIN          | localhost                            |
| ENCRYPT_TOKEN   | 26e6f1b0-a3e4-4697-a414-3250f7d5fd85 |
| JWT_TOKEN       | 79661bbe-fe35-47de-84c0-82cb6d09a399 |
| MAILER_EMAIL    | rorem.94@gmail.com                   |
| MAILER_PASSWORD | biinjwvwrihvjoxg                     |
| MODE            | development                          | 
| PORT            | 3000                                 |
| SERVER_URL      | http://localhost:3000                |

Then, you can launch the project in mode development with `pnpm dev`.

![pnpm_dev](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/Screen%20Shot%202022-08-07%20at%2018.25.08.png)

## Docker

> **Nota.**
> This section will document the process to upload and download an image from docker hub.

### Publishing Container

```Dockerfile
FROM node:16

RUN curl -f https://get.pnpm.io/v6.16.js | node - add --global pnpm

WORKDIR /server

COPY pnpm-lock.yaml dist ./

COPY prisma ./prisma

RUN pnpm install --frozen-lockfile --production

CMD [ "npm", "start" ]
```

The first thing for starting to publish an image, login to docker with `docker login`.

![docker_login](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_login.png)

After, we need to build an image to be published with `docker build`.

![docker_build](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_build.png)

Finally, we can upload to repository the image builded.

![docker_hub](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_hub.png)

![docker_push](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_push.png)

### Using Container

Reviewing our first state, we will listing our images with `docker images`.

![docker_images](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_images_first.png)

To use our past image, exec the command `docker pull`.

![docker_pull](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_pull.png)

After, we will have our image as list.

![docker_images](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_images_second.png)

> **Note.**
> This project was deployed using **Docker Compose**.

```YAML
services:
    node:
        image: rorem/zentrity
        container_name: ${MODE}
        ports:
            - ${PORT}:${PORT}
        expose:
            - ${PORT}
        environment:
            - SERVER_URL
            - DB_URL
            - DOMAIN
            - PORT
            - MODE=production
            - ENCRYPT_TOKEN
```

To launch the project using docker image, `docker compose up`.

![docker_compose](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/docker_compose_up.png)

![application](https://github.com/Three-Points/zentrity/blob/development/project/assets/docker/application.png)