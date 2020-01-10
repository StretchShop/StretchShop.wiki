# Quick guide to run with Docker

Before trying to run app, make sure you have:
- Docker and docker-compose installed
- webserver installed (eg. nginx or apache) and running
- firewall with port 80 allowed.

## With Docker Compose

1. download [docker-compose.yml](https://github.com/Wradgio/StretchShop/blob/master/docker/mono/docker-compose.yml)
2. download [docker-compose.env](https://github.com/Wradgio/StretchShop/blob/master/docker/mono/docker-compose.env)
3. and run `docker-compose up` 

## With containers

1. Install Docker if not installed.
2. In terminal run `docker pull mongo:latest`
3. `docker container run -d --name mongo mongo`
4. `docker pull wradgio/stretchshop:latest`
5. `docker container run -p 3000:80 -d --name stretchshop stretchshop`

# Quick guide to develop

1. Create directory for your project and clone there GitHub code `$ git clone https://github.com/Wradgio/StretchShop.git .` (notice dot ) in your project directory.
2. run `$ npm install` to install required libraries.
3. `npm run dev`
