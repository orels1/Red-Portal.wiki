# Deployment of cogs.red (red-portal)

Red-Portal is built to be deployed as a docker container, and to be ran on Google Container Engine

# Setup

## Host machine

### Env Vars

Red-Portal needs 2 env vars on the docker-host machine

**githubToken** - needed to access and parse github data, [more on github tokens here](https://developer.github.com/v3/oauth_authorizations/#create-a-new-authorization)

**mlabUri** - red-portal is configured to interact with mongolab as a MongoDB hosting solution, but you can use any other host, just provide a proper mongo url with basic auth
If not provided, app will try to connect to a local instance of mongoDB on the default port

### Docker

You will need to run Docker v1.12 or newer for app to work 100%

Docker image is currently setup to be built on your own machine and then pushed to the docker hub, from which it can be pulled from GKE's Kubernetes (Google Container Engine, not to be confused with Google Compute Engine)

**Image url:** [orels1/red-portal](https://hub.docker.com/r/orels1/red-portal/)

## Dev Machine

**Current setup is heavily GKE (Kubernetes) oriented**

I use Gulp to build and deploy my images

### Gulp settings

You will need to change some variables inside gulpfile.js, if you want to build your own version of red-portal

- imageName
- containerName

Both are pretty self-explanatory, the latter is responsible for the Kubernetes deployment

### Kubernetes

You will need to have a **gcloud cli** on your machine, as well as working kubectl command. You can read more on how to configure those in GKE's docs.

### Discord webhooks

I setup discord webhooks to inform me of build and deployment status, to make them work, create a webhook on your server, copy it's url and save it to the **gulpDiscordHook** env var

There are 4 messages currently being sent

- Docker image build start
- Docker image build completion
- Docker push start
- Docker push and kubernetes rolling-update completion

All the operations have execution times attached, just for good measure

# Run build & deploy

When you got everything setup, the actual build and deploy process comes down to one command

```
gulp deploy
```

Use that and go get some ☕️, it will take a while to finish everything. When the project will be deployed - it will notify you via webhook (or you can see it in console, hooks were setup, so you can build remotely)

