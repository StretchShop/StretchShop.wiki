[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# API service

This is gateway service for calls from outside. While backend services can reach each other without need of any gateway, any calls from outside have to go here to reach service action. It mostly listens and redirects requests.

Next paragraphs will try to explain logic of some selected parts of this service.

## Settings

Settings are crucial part of API service and strongly affect how applications works. They are closely bound to `.env` environment variables.

### https

Settings to use if you need to run StretchShop with https. For production environment it's recommended to NOT use this option, but have your StretchShop running behind some proxy server.

### cors

Use CORS settings to setup your development environment with hot-reload option. When deployed, both backend and frontend should run on same domain and you don't need CORS settings.

### port

Port on which StretchShop API service would be listening.

### routes

Routes that API is listening, handling and if set, redirecting to services to process.

### assets

Path to directory with assets (eg. compiled frontend).

## Methods

Methods in API service are used mostly to process very basic data received from requests or returned from other services.

### authorize

With JWT, https and secured cookies as main authorization techniques, 

### processUpload

Logic of global processing of incoming file uploads and saving them into folder for static files, that can be served by separate server. Every service has its own directory with files organized into folders.

### afterCallAction

Method that is called after request has been process by action and is ready to be output. It can be used for example by Server Side Renderer to create static entrances of frontend application.