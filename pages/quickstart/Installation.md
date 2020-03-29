# Installation options

  1. [npm](#quick-guide-to-run-with-npm) - quick and easy.
  2. [Docker](#quick-guide-to-run-with-docker) - for bigger load and more serious usage.
  3. [Git](#quick-guide-for-developers) - for contributors and developers.

## Quick guide to run with **npm**

Before trying to run app from docker image, make sure you have:
1. **Node.js** with **npm** installed
2. **MongoDB** running - if you have docker, you can get it running using this `docker container run -d --name mongo mongo`

### Once you have all that's required
- in terminal run `npm i stretchshop`


## Quick guide to run with **Docker**

Before trying to run app from docker image, make sure you have:
- **Docker** and **docker-compose** installed
- for production, you need - web-server installed (eg. nginx or apache) and running
- firewall with port 80 allowed.

Note: You can run it even without web-server and firewall just with docker, but it will run on port 3000. That's fine to try it on localhost (https://localhost:3000).

### With Docker Compose

1. download [docker-compose.yml](https://github.com/Wradgio/StretchShop/blob/master/docker/mono/docker-compose.yml)
2. download [docker-compose.env](https://github.com/Wradgio/StretchShop/blob/master/docker/mono/docker-compose.env)
3. and run `docker-compose up` 

### With containers

1. Install Docker if not installed.
2. In terminal run `docker pull mongo:latest`
3. `docker container run -d --name mongo mongo`
4. `docker pull wradgio/stretchshop:latest`
5. `docker container run -p 3000:80 -d --name stretchshop stretchshop`

## Quick guide for **developers**

1. Create directory for your project and clone there GitHub code `$ git clone https://github.com/Wradgio/StretchShop.git .` (notice dot ) in your project directory.
2. run `$ npm install` to install required libraries.
3. `npm run dev`
