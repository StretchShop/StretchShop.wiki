[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Installation options

1. [npm](#npm) — **your own project**. Quick development environment with demo data.
2. [Docker](#docker) — **compose stacks** (monolith, micro, mixed) or a single container.
3. [Git](#git) — **this repository**, for contributors and anyone who wants the source.

If you prefer video over text, this one describes the NPM installation:

[![StretchShop Installation](https://img.youtube.com/vi/OfzU6--DjvM/0.jpg)](https://www.youtube.com/watch?v=OfzU6--DjvM)

Visit StretchShop Youtube Channel to see more https://www.youtube.com/channel/UCWge8fht1i0Wp0q2g9q2t6Q

## **NPM**

Before trying to run the app using npm, make sure you have:
1. **Node.js 22.23+** with **npm** (https://nodejs.org/en/download/). StretchShop `engines` and the Docker image both target Node 22.
2. **MongoDB 7** running — with Docker: `docker container run -d -p 27017:27017 --name mongo mongo:7`.

> Note: This NPM setup is for development and demo purposes.

### Once you have all that's required
1. In a terminal, go to the directory where you want the project.
2. Run `npm i stretchshop`.

This installs the latest **published** stretchshop package and creates your project. For features that are only on git `master`, use the [Git](#git) installation instead.

### To Run with the Demo data

#### 1. Get demo data
Demo data is loaded automatically on `npm install` via `demo/demo.js` (`postinstall`). If you need to reload it manually:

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
- **Don't have required permissions** — If you don't have required permissions on your work computer, ask an administrator. If you don't have them on servers, don't grant them for this path — the NPM setup is not for test, stage, or production (use Docker for that).
- **No MongoDB connection**. Check that MongoDB is running on port **27017**. If it requires authentication, edit `.env`.
- **Node version**. `npm install` will warn or fail if Node is older than 22.23.

## **Docker**

Before trying to run the app from Docker, make sure you have:
- **Docker** with Compose v2 (`docker compose`)
- for production, a reverse proxy (nginx, Caddy, or the Traefik service in compose) and a firewall that allows the public HTTP(S) port

> Note: You can run it with Docker only. Traefik exposes port **3100** in compose stacks; the StretchShop container listens on port **3000**.

### With Docker Compose

Each layout under `docker/` includes MongoDB 7, NATS, Redis 7.4, and Traefik 3. Pick a mode (see [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability)):

| Layout | Path | What runs |
|--------|------|-----------|
| Monolith | `docker/mono/` | One StretchShop container (all services) |
| Micro | `docker/micro/` | One container per service; API also loads `metrics` and `openapi` |
| Mixed | `docker/mixed/` | Grouped containers (api+users+metrics+openapi / catalog / commerce) |

1. Download YAML, e.g. [docker-compose.yml](https://raw.githubusercontent.com/StretchShop/StretchShop/master/docker/mono/docker-compose.yml)
2. Download ENV [docker-compose.env](https://raw.githubusercontent.com/StretchShop/StretchShop/master/docker/mono/docker-compose.env)
3. Set **required production secrets** in the env file: `JWT_SECRET` and `COOKIES_KEY` (`openssl rand -hex 32`). Do not leave the placeholders empty in `NODE_ENV=production`.
4. Run `docker compose up` from that directory (or pass `-f` to the compose file).
5. Access via Traefik at http://localhost:3100 or directly at http://localhost:3000 .

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/quickstart/Installation/docker-homepage.png)

In **micro** and **mixed** layouts the API container must include `openapi` in `SERVICES` or `/openapi/ui` returns `503`. See [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service).

### Custom Docker build

Build from the repository root using the multistage `Dockerfile` (Node 22 Alpine, non-root user `stretchshop`):

```bash
docker build -t stretchshop:local .
```

The image runs `npm start` (`moleculer-runner`) as a non-root user. `postinstall` / demo data is **not** run in the image (`npm ci --omit=dev --ignore-scripts`).

### With containers

1. Install Docker if not installed.
2. `docker pull mongo:7`
3. `docker container run -d -p 27017:27017 --name mongo mongo:7`
4. `docker pull wradgio/stretchshop:latest` (published demo image) **or** build locally as above.
5. Get an environment file: `curl -o .env https://raw.githubusercontent.com/StretchShop/StretchShop/master/docker/mono/docker-compose.env` and update:
    1. Comment out `TRANSPORTER` for single-container mode: `#TRANSPORTER=nats://...`
    2. Set `MONGO_URI=mongodb://localhost:27017/stretchshop_demo`
    3. Set `JWT_SECRET` and `COOKIES_KEY`
6. `docker container run -p 3000:3000 --env-file .env --rm --name stretchshop-test wradgio/stretchshop:latest`
7. See it at http://localhost:3000 .

## Git

1. Clone the repository: `git clone https://github.com/StretchShop/StretchShop.git .` (notice the trailing dot if you already created the directory).
2. Copy `.env.example` to `.env` and adjust settings (`MONGO_URI`, site URL, mail, Stripe, reCAPTCHA).
3. Run `npm install` to install dependencies and load demo data. Use `npm ci --ignore-scripts` if you do not want demo data.
4. Run `npm run dev`.
5. Optional: `npm run lint` and `npm test`. See [Automated testing](https://github.com/StretchShop/StretchShop/wiki/Automated-testing) and [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing).

The compiled SPA is served from `public/`. Frontend source is the private [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) repository — buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products).

For deployment mode details see [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability).
