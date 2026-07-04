[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Installation options

1. [npm](#npm) - **your own project**. This is quick and easy way to create development environment for your own e-shop project, with demo data - so you can try it in minutes.
2. [Docker](#docker) - **latest StretchShop container** for quick demo or if you don't need customization.
3. [Git](#git) - **for contributors** and everyone who like to see the code.

If you prefer video over text, this one describes the NPM installation:

[![StretchShop Installation](https://img.youtube.com/vi/OfzU6--DjvM/0.jpg)](https://www.youtube.com/watch?v=OfzU6--DjvM)

Visit StretchShop Youtube Channel to see more https://www.youtube.com/channel/UCWge8fht1i0Wp0q2g9q2t6Q

## **NPM**

Before trying to run app using npm, make sure you have:
1. **Node.js** (18+) with **npm** installed (https://nodejs.org/en/download/)
2. **MongoDB** running - if you have docker, you can get it running using `docker container run -d -p 27017:27017 --name mongo mongo:7`.

> Note: This NPM setup is for development and demo purposes.

### Once you have all that's required
1. In terminal, go to your working directory where you want to have your project.
2. Run `npm i stretchshop`.

This installs the latest published stretchshop package and creates your project. For the newest codebase features, use the [Git](#git) installation instead.

### To Run with the Demo data

#### 1. Get demo data
Demo data is loaded automatically on `npm install` via `demo/demo.js` (postinstall). If you need to reload it manually:

```bash
npm run demo
```

Or from an npm-installed project:

```bash
node node_modules/stretchshop/demo/demo.js base
```

If your MongoDB requires authentication, pass username and password as additional arguments to the demo data script.

> Note: Demo connects to MongoDB using the `MONGO_URI` from your `.env` file (default `mongodb://localhost:27017/stretchshop_demo`).

#### 2. Run on localhost port 3000
After demo data is installed, run:

```bash
npm run dev
```

View the demo at http://localhost:3000 .

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/quickstart/Installation/npm-demo-products.png)

### Possible issues
- **Don't have required permissions** - If you don't have required permissions on your work computer, ask administrator to get them. If you don't have required permissions on servers, don't get them - this NPM setup is not for test, stage or production (use Docker for that).
- **No MongoDB connection**. Check if MongoDB is correctly installed, running on port **27017**. If your MongoDB requires authentication, edit your `.env` file.


## **Docker**

Before trying to run app from docker image, make sure you have:
- **Docker** and **docker-compose** installed
- for production, you need a web-server installed (eg. nginx or apache) and running
- firewall with port 80 allowed.

> Note: You can run it even without web-server and firewall just with docker. Traefik exposes port **3100** in compose stacks; the StretchShop container listens on port 3000.

### With Docker Compose

The compose stack includes MongoDB 7, NATS, Redis 7.4, and Traefik 3.

1. Download YAML [docker-compose.yml](https://raw.githubusercontent.com/StretchShop/StretchShop/master/docker/mono/docker-compose.yml)
2. Download ENV [docker-compose.env](https://raw.githubusercontent.com/StretchShop/StretchShop/master/docker/mono/docker-compose.env)
3. Run `docker-compose up` to start StretchShop in monolith mode.
4. Access via Traefik at http://localhost:3100 or directly at http://localhost:3000 .

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/quickstart/Installation/docker-homepage.png)

### Custom Docker build

Build from the repository root using the multistage `Dockerfile` (Node 22 Alpine, non-root user):

```bash
docker build -t stretchshop:local .
```

### With containers

1. Install Docker if not installed.
2. `docker pull mongo:7` to get MongoDB container.
3. `docker container run -d -p 27017:27017 --name mongo mongo:7` to run it.
4. `docker pull wradgio/stretchshop:latest` to get latest StretchShop container.
5. Get an environment file: `curl -o .env https://raw.githubusercontent.com/StretchShop/StretchShop/master/docker/mono/docker-compose.env` and update:
    1. Comment out `TRANSPORTER` for single-container mode: `#TRANSPORTER=nats://...`
    2. Set `MONGO_URI=mongodb://localhost:27017/stretchshop_demo`
6. `docker container run -p 3000:3000 --env-file .env --rm --name stretchshop-test wradgio/stretchshop:latest`
7. See it at http://localhost:3000 .

## Git

1. Clone the repository: `git clone https://github.com/StretchShop/StretchShop.git .` (notice the dot).
2. Run `npm install` to install dependencies and load demo data.
3. Copy `.env.example` to `.env` and adjust settings.
4. Run `npm run dev`.
5. Optional: run `npm test` to verify with Jest. See [Automated testing](https://github.com/StretchShop/StretchShop/wiki/Automated-testing).

For deployment mode details see [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability).
