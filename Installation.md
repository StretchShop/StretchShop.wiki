# Quick guide to run with Docker

Before trying to run app, make sure you have:
- Docker and docker-compose installed
- webserver installed (eg. nginx or appache) and running
- firewall with port 80 allowed.

## With Docker Compose

1. download "docker-compose.yml"
2. download "docker-compose.env"
3. and run `docker-compose up` 

## With containers

1. Install Docker if not installed.
2. In terminal run `docker pull mongo:latest`
3. `docker container run -d --name mongo mongo`
4. `docker pull wradgio/stretchshop:latest`
5. `docker container run -p 3000:80 -d --name stretchshop stretchshop`

# Quick guide to develop

1. Install Node.js
2. In terminal run `npm install stretchshop`
3. make sure you are running Mongo DB (if not, you can use steps 2. and 3. from "Quick guide to run with Docker - With containers") or install it on your system or use some Mongo DB hosting service.
5. `npm run dev`
